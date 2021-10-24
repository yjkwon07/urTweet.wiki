
## helper/type.d.ts

- [전체코드](https://github.com/yjkwon07/urTweet/blob/main/front/modules/helper/type.d.ts)
- helper에서 공통으로 사용하는 type 관리

### 코드 설명

```ts
import { ActionCreatorWithPreparedPayload } from '@reduxjs/toolkit';

import { FetchStatusActionPayload } from '@modules/fetchStatus/@types';

export interface RequestCommonMeta extends SubPartial<FetchStatusActionPayload['data'], 'actionList'> {
  keyName?: string;
  isLoadMore?: boolean;
}

export type ActionMetaPayload<P, M> = ActionCreatorWithPreparedPayload<[payload: P, meta?: M], P, string>;

export type PromiseAction<R, S, F, M> = {
  payload: R;
  meta?: M;
  resolve?: (value: S) => void;
  reject?: (value: CustomAxiosError<F>) => void;
};

export type FetchAction<R, S, F, M> = {
  TYPE: string;
  request: ActionMetaPayload<R, M>;
  success: ActionMetaPayload<S, M>;
  failure: ActionMetaPayload<F, M>;
};
```

- `RequstCommonMeta`: api call에서 이루어지는 공통으로 사용되는 meta
	- meta의 특성은 request마다 개별적으로 구성이 될 수 있으므로, `<M extends RequstCommonMeta>` 형식으로 사용하게 됨
- `ActionMetaPayload`: payload, meta를 사용하는 action type
- `PromiseAction`: `createRequestAsyncThunk`에서 만들어지는 action 객체 타입
- `FetchAction`: 해당 타입을 사용하는 변수들로 함수의 파라미터 리턴 타입을 유추하게끔 만들어주기 위해 타입 지정

## helper/createRequestAsyncThunk.ts

- [전체코드](https://github.com/yjkwon07/urTweet/blob/main/front/modules/helper/createRequestAsyncThunk.ts)
- `action`은 순차적 방식이다. **(ContextApi 같이 batch 방식이 아님)**
- api 요청후 수행(fetch)은 `promise  task 영역`에서 이루어지기 때문에, 해당 요청의 결과는 `selector`를 통해 확인(fetchStatus[Type].status === "SUCCESS") 하고, useEffect, useMemo 같이 훅스를 통해 callback 함수를 호출 한다. 
	- 이 훅스 안의 콜백은 어디서 해당 값이 바뀌었는지 추적을 해야하는 번거로움이 있다.
	- 하나의 api 요청으로, 성공한 fetch후에 부가작업이 함수 handle~마다 다르게 된다면, 부가 meta 인자를 넣어줄 수 밖에 없을것이다. 하지만, 이것은 뷰를 위한 meta 작업이 되므로 삼가해야하는 코드 컨벤션이라고 생각한다.
- 여기서 `promise async-await` 처럼 비동기 함수를 기다리게 하기위해, `dispatch`을 `promise`로 감싸게 해주는  helper 함수를 만들었다.

### 코드 설명

```ts
import { Dispatch } from '@reduxjs/toolkit';

import { ActionMetaPayload } from './type';

export const createRequestAsyncThunk = <R, S, M>(action: ActionMetaPayload<R, M | undefined>) => {
  return (payload: R, meta?: M) => (dispatch: Dispatch) => {
    return new Promise<S>((resolve, reject) => {
      dispatch({ ...action(payload, meta), resolve, reject });
    });
  };
};
```

- `resolve`, `reject`를 부가적으로 값을 던지게 하여, 해당 saga, thunk영역에서 결과 값을 해당 호출 인자로 넣게 되면, 자연스럽게 `handle~ 함수`안에서 **부가 작업을 이루어질 수 있게 된다.**
	- `redux-thunk`를 사용하여 미들웨어에서 disptatch를 전달해주게 되므로, helper 모듈을 따로 만들 수 있다.

### resolve, reject를 호출 안하게 된다면, 메모리 부족 현상처럼 성능에 영향이 미치지 않을까? 

- [이슈 확인](https://github.com/yjkwon07/urTweet/issues/6) => **결론은 성능에서 상관없다.**

## helper/createFetchAction.ts

- [전체코드](https://github.com/yjkwon07/urTweet/blob/main/front/modules/helper/createRequestAction.ts)
-  api 요청 타입이름과 액션생성자를 리턴하는 helper 함수

### 코드 설명

```ts
import { createAction } from '@reduxjs/toolkit';

import { createRequestAsyncThunk } from './createRequestAsyncThunk';
import { RequestCommonMeta } from './type';

export const createFetchAction = <
  R,
  S,
  F extends ErrorCommonRes = ErrorCommonRes,
  M extends RequestCommonMeta = RequestCommonMeta,
>(
  type: string,
) => {
  const REQUEST = `${type}/request`;
  const SUCCESS = `${type}/success`;
  const FAILURE = `${type}/failure`;

  const action = {
    TYPE: type,
    request: createAction(REQUEST, (payload: R, meta?: M) => ({ payload, meta })),
    success: createAction(SUCCESS, (payload: S, meta?: M) => ({ payload, meta })),
    failure: createAction(FAILURE, (payload: F, meta?: M) => ({ payload, meta })),
  };
  const asyncThunk = createRequestAsyncThunk<R, S, M>(action.request);
  return { ...action, asyncThunk };
};
```
- requset, success, failure: `action 생성자` 함수
- asyncTunk: `promise` 안에 dispatch 하여  `async-await` 을 할 수 있는 `action 생성자` 함수
- `F 타입`: ErrorCommonRes가 포함되도록 설정, default 또한 ErrorCommonRes
- `M 타입`: RequestCommonMeta가 포함되도록 설정, default 또한 RequestCommonMeta

## helper/createRequestSaga.ts

- [전체코드](https://github.com/yjkwon07/urTweet/blob/main/front/modules/helper/createRequestSaga.ts)
- api 요청은 `api request => api[success | failure]` 순으로 작업이 이루어진다. **(불변 흐름)**
- 이과정에서 `fetchStatus(reducer)`의 action을 호출하여, store를 들여다보는 컴포넌트는 현재 진행중인 fetch 상태를 들여다 볼 수 있게 해야한다.
-  위 과정은 fetch 요청에서는 무조건 필요한 플로우가 되면서,  **반복 코드가 눈에 띄게 된다.**
- 목적 코드를 한눈에 알아볼 수 있게, 해당 과정을 `하나의 제너레이터 사가 함수`를 리턴해주는 helper 함수를 만들어 `코딩 생산성`을 높여주고자 만들었다.
 
### 코드 설명

```ts
import { AxiosResponse } from 'axios';
import { call, put } from 'redux-saga/effects';

import { CustomAxiosError } from '@typings/type';
import isCustomAxiosError from '@utils/isCustomAxiosError';

import { fetchStatusAction } from '../fetchStatus';
import { FetchAction, PromiseAction, RequestCommonMeta } from './type';

export const createFetchSaga = <R, S, F, M extends RequestCommonMeta>(
  fetchAction: FetchAction<R, S, F, M>,
  requestCall: (query: R | never) => Promise<AxiosResponse<S>>,
  successCall?: (data: S) => void,
  failureCall?: (error: CustomAxiosError<F>) => void,
) => {
  return function* (action: PromiseAction<R, S, F, M>) {
    const actionList = action.meta?.actionList;
    try {
      yield put(fetchStatusAction.requestFetchStatus({ type: fetchAction.TYPE, actionList }));
      const { data }: AxiosResponse<S> = yield call(requestCall, action.payload);
      yield put(fetchAction.success(data, action.meta));
      yield put(fetchStatusAction.successFetchStatus({ type: fetchAction.TYPE, response: data, actionList }));
      if (successCall) {
        yield call(successCall, data);
      }
      if (action.resolve) {
        action.resolve(data);
      }
    } catch (error) {
      if (isCustomAxiosError(error)) {
        const { data }: AxiosResponse<F> = error.response;
        yield put(fetchAction.failure(data, action.meta));
        yield put(fetchStatusAction.failureFetchStatus({ type: fetchAction.TYPE, response: error, actionList }));
        if (failureCall) {
          yield call(failureCall, error);
        }
        if (action.reject) {
          action.reject(error);
        }
      }
    }
  };
};
 ```

 - 여기서 주목할 점은 `requestCall`매개변수로 모든 함수를 받도록 하였다.
   - 해당 매개변수는 `제너레이터`, `promise 객체를 리턴하는 함수`를 모두 받고, **<S, F>타입을 가진 response 값을 리턴하도록 만들어주면 된다.** 
   - 이 설정으로 request를 `[prevFetch, successCallback, FailureCallback]` 고려를 해야한다면, [successCall | failureCall] `제너레이러터`를 만들어서 사용한다.
   -  `단순 api 통신`은 해당 `request Fetch 요청 함수`를 매개인자로 전달한다.
 - `M 의 제너릭 타입`은 `RequestCommonMeta 타입`이 무조건 포함시키도록 한다.
   - `actionList`의 기능은 [해당 이슈](https://github.com/yjkwon07/urTweet/issues/7)에서 확인
- action[resolve | reject]은 `helper/createRequestAsyncThunk.ts` 에서 만들어준 인자 값이다.
- **error처리가 가장 고민이 큰 부분이다.** => 로직이 바뀔 수 있다.
  - `requestAction.failure`: 요청한 액션에서는 F 타입을 가진 값을 전달한다.
  - `fetchStatusAction.failureFetchStatus`: 해당 error의 전체 데이터 값을 전달한다.
	  - side-effect를 할 때, F 타입 외의 데이터가 필요할 수 있다고 판단
  - `action.reject`: 해당 error의 전체 데이터 값을 전달한다.
	  - side-effect를 할 때, F 타입 외의 데이터가 필요할 수 있다고 판단

### [case1]. createRequestSaga의 requestCall 작업([action.resolve | action.reject] 전)
  - 에러가 나오게 된다면 자동으로 createRequestSaga의 catch에 잡히게 된다.
 
```ts
function* watchCreatePost() {
  yield debounce(
    300,
    postAction.fetchCreatePost.request,
    createFetchSaga(postAction.fetchCreatePost, requestCreatePost, function* (data) {
      yield put(userAction.addPostToMe(data.resData.id));
    }),
  );
}
```

### [case2]. createRequestSaga 작업 완료 후의 작업([action.resolve | action.reject] 후) 

```ts
const removePostSaga = createRequestSaga(postAction.removePost, postAction.removePost.requestAPI);

function* watchRemovePost() {
  yield takeLatest(postAction.removePost.request, function* (action) {
    yield call(createFetchSaga(postAction.fetchCreatePost, requestCreatePost), action);
    const rootState: RootState = yield select();
    const { status, data } = rootState.FETCH_STATUS[postAction.removePost.TYPE];
    if (status === 'SUCCESS') {
      yield put(removePostToMe(data.PostId));
    }
  });
}
```

## 한계점

- **saga의 call함수 리턴 타입은 항상 지정해줘야하는 번거로움은 여전히 해소를 못하고 있다...** [해당 이슈](https://github.com/redux-saga/redux-saga/issues/884)