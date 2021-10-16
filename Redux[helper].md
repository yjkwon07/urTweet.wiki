## helper/type.d.ts

- [전체코드](https://github.com/yjkwon07/urTweet/blob/main/front/modules/helper/type.d.ts)
- helper에서 공통으로 사용하는 type 관리
- `RequstCommonMeta`: api call에서 이루어지는 공통으로 사용되는 meta
	- meta의 특성은 request마다 개별적으로 구성이 될 수 있으므로, `<M extends RequstCommonMeta>` 형식으로 사용하게 됨
- `ActionMetaPayload`: payload, meta를 사용하는 action type

```ts
import { ActionCreatorWithPreparedPayload } from '@reduxjs/toolkit';

import { FetchStatusActionPayload } from '@modules/fetchStatus';

export interface RequestCommonMeta extends SubPartial<FetchStatusActionPayload['data'], 'actionList'> {
  keyName?: string;
  isLoadMore?: boolean;
}

export type ActionMetaPayload<P, M> = ActionCreatorWithPreparedPayload<[payload: P, meta?: M], P, string>;
```

## helper/createRequestAsyncThunk.ts

- [전체코드](https://github.com/yjkwon07/urTweet/blob/main/front/modules/helper/createRequestAsyncThunk.ts)
- action은 순차적 방식이다. (ContextApi 같이 batch 방식이 아님)
- api 요청후 수행(fetch)은 promise  task 영역에서 이루어지기 때문에, 해당 요청의 결과는 selector를 통해 확인 하고, useEffect, useMemo 같이 훅스를 통해 callback 함수를 호출 한다. 
	- 이 훅스 안의 콜백은 어디서 해당 값이 바뀌었는지 추적을 해야하는 번거로움이 있다.
	- 하나의 api 요청으로, 성공한 fetch후에 부가작업이 함수 handle~마다 다르게 된다면, 부가 meta 인자를 넣어줄 수 밖에 없을것이다. 하지만, 이것은 뷰를 위한 meta 작업이 되므로 삼가해야하는 코드 컨벤션이라고 생각한다.
- 여기서 promise async-await 처럼 기다리게 하기위해, dispatch을 promise를 감싸게 해준다.
- resolve, reject를 부가적으로 값을 던지게 하여, 해당 saga, thunk영역에서 결과 값을 해당 호출 인자로 넣게 되면, 자연스럽게 handle~ 함수안에서 부가 작업을 이루어질 수 있게 된다.
	- redux-thunk를 사용하여 미들웨어에서 disptatch를 전달해주게 되므로, helper 모듈을 따로 만들 수 있다.
- [resolve, reject를 안하게 된다면?](https://github.com/yjkwon07/urTweet/issues/6)
	- 결론은 성능에서 상관없다.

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

## helper/createRequestAction.ts

- [전체코드](https://github.com/yjkwon07/urTweet/blob/main/front/modules/helper/createRequestAction.ts)
-  api 요청의 관한 타입명과 액션생성자를 리턴하는 helper 함수
- requestAPI `api 함수` 포함 됨	
	-  createRequestAction 함수를 호출할 때, requestAPI  함수 인자로 제너릭에 type을 자동 정의를 할 수 있게 위함.
	- **컴파일 시점에서 reqeustAPI 함수가 정의됨**, 제너릭을 명시하게 되면, 컴파일 시점에 타입스크립트 정의는 사라지게됨
	- 현재는 requestAPI만 인자로 전달해주면 코드 가독성을 높여주기 때문에 선정하게 됨 
- requset, success, failure: `action 생성자` 함수
- asyncTunk: `promise` 안에 dispatch 하여  `async-await` 을 할 수 있는 `action 생성자` 함수

```ts
import { createAction } from '@reduxjs/toolkit';
import { AxiosResponse } from 'axios';

import { createRequestAsyncThunk } from './createRequestAsyncThunk';
import { RequestCommonMeta } from './type';

export const createRequestAction = <R, S, M extends RequestCommonMeta>(
  type: string,
  requestAPI: (query: R) => Promise<AxiosResponse<S>>,
) => {
  const REQUEST = `${type}/request`;
  const SUCCESS = `${type}/success`;
  const FAILURE = `${type}/fail`;

  const action = {
    TYPE: type,
    request: createAction(REQUEST, (payload: R, meta?: M) => ({ payload, meta })),
    success: createAction(SUCCESS, (payload: S, meta?: M) => ({ payload, meta })),
    failure: createAction(FAILURE, (payload: AxiosResponse, meta?: M) => ({ payload, meta })),
    requestAPI,
  };
  const asyncThunk = createRequestAsyncThunk<R, S, M>(action.request);
  return { ...action, asyncThunk };
};
```

## helper/createRequestSaga.ts

- [전체코드](https://github.com/yjkwon07/urTweet/blob/main/front/modules/helper/createRequestSaga.ts)
- request, success, failure이 api 통신 과정에서 동시에 발생되므로, 하나의 generator 함수를 반환 해주는 helper 함수를 작성

```ts
import { AxiosResponse } from 'axios';
import { call, put } from 'redux-saga/effects';

import { CustomAxiosError } from '@typings/type';
import isCustomAxiosError from '@utils/isCustomAxiosError';

import { fetchStatusAction } from '../fetchStatus';
import { ActionMetaPayload, RequestCommonMeta } from './type';

type PromiseAction<R, S, M> = {
  payload: R;
  meta?: M;
  resolve?: (value: S) => void;
  reject?: (value: CustomAxiosError) => void;
};

export const createRequestSaga = <R, S, M extends RequestCommonMeta>(
  actionCreator: {
    TYPE: string;
    request: ActionMetaPayload<R, M | undefined>;
    success: ActionMetaPayload<S, M | undefined>;
    failure: ActionMetaPayload<AxiosResponse, M | undefined>;
  },
  requestCall: (...args: any[]) => any,
) => {
  return function* (action: PromiseAction<R, S, M>) {
    const actionList = action.meta?.actionList;
    try {
      yield put(fetchStatusAction.requestFetchStatus({ type: actionCreator.TYPE, actionList }));
      const { data }: AxiosResponse<S> = yield call(requestCall, action.payload);
      yield put(actionCreator.success(data, action.meta));
      yield put(fetchStatusAction.successFetchStatus({ type: actionCreator.TYPE, data, actionList }));
      if (action.resolve) {
        yield call(action.resolve, data);
      }
    } catch (error) {
      if (isCustomAxiosError(error)) {
        yield put(actionCreator.failure(error.response.data, action.meta));
        yield put(
          fetchStatusAction.failureFetchStatus({ type: actionCreator.TYPE, data: error.response.data, actionList }),
        );
        if (action.reject) {
          yield call(action.reject, error);
        }
      }
    }
  };
};
```

-  createRequestSaga에서 만든 generator 함수를 연결하는 방법

```ts
const removePostSaga = createRequestSaga(postAction.removePost, postAction.removePost.requestAPI);

function* watchRemovePost() {
  yield takeLatest(postAction.removePost.request, function* (action) {
    yield call(removePostSaga, action);
    const rootState: RootState = yield select();
    const { status, data } = rootState.FETCH_STATUS[postAction.removePost.TYPE];
    if (status === 'SUCCESS') {
      yield put(removePostToMe(data.PostId));
    }
  });
}
```