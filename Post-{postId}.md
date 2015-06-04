ref. https://developers.facebook.com/docs/graph-api/reference/v2.3/post

Facebook 3.x:

```java
/* make the API call */
new Request(
    session,
    "/{post-id}",
    null,
    HttpMethod.GET,
    new Request.Callback() {
        public void onCompleted(Response response) {
            /* handle the result */
        }
    }
).executeAsync();
```

Facebook 4.x:

```java
GraphRequest.executeBatchAsync(
    new GraphRequestBatch(
        new GraphRequest.newGraphPathRequest(
            accessToken,
            "/{post-id}",
            new GraphRequest.Callback() {
                @Override
                public void onCompleted(GraphResponse response) {
                    /* handle the result */
                }
            }
        )
    )
);
```

ref.

* [com.facebook.GraphRequest](https://developers.facebook.com/docs/reference/android/current/interface/GraphRequest/)
* [com.facebook.GraphRequest.Callback](https://developers.facebook.com/docs/reference/android/current/interface/GraphRequest.Callback/)
* [com.facebook.GraphResponse](https://developers.facebook.com/docs/reference/android/current/class/GraphResponse/)

```java
import retrofacebook.v4.RetroFacebook;

@RetroFacebook
abstract class Facebook {

    @GET("/{postId}")
    Observable<Post> getPost(@Path String postId);

    public static Facebook create() {
        return new RetroFacebook_Facebook();
    }
}
```

```java
public class RetroFacebook_Facebook extends Facebook {

    @Override
    public Observable<Post> getPost(String postId) {
        return Observable.create(new OnSubscribeGraphResponse(
                new GraphRequest.newGraphPathRequest(
                    AccessToken.getCurrentAccessToken,
                    "/" + postId, /* GraphRequest.Callback */ null // setCallback
                )
            )
        );
    }

    public class OnSubscribeGraphResponse implements Observable.OnSubscribe<GraphResponse> {
        public GraphRequest mCurrentRequest;
        public GraphRequest mNextRequest;

        public OnSubscribeGraphResponse(GraphRequest request) {
            mNextRequest = request;
        }

        @Override
        public void call(final Subscriber<? super GraphResponse> sub) {
            if (mNextRequest != null) {
                mCurrentRequest = mNextRequest;

                mCurrentRequest.setCallback(new GraphRequest.Callback() {
                    @Override
                    public void onCompleted(GraphResponse response) {
                        try {
                            FacebookRequestError requestError = response.getError();
                            FacebookException exception = (requestError == null) ? null : requestError.getException();

                            /* move into Observable.map()
                            if (response.getJSONObject() == null && exception == null) {
                                exception = new FacebookException("GraphObjectPagingLoader received neither a result nor an error.");
                            }
                            */

                            if (exception != null) {
                                sub.onError(exception);
                            } else {
                                sub.onNext(response);
                                mNextRequest = response.getRequestForPagedResults(GraphResponse.PagingDirection.NEXT);

                                if (mNextRequest != null) {
                                    call(sub);
                                } else {
                                    sub.onCompleted();
                                }
                            }
                        } catch (Throwable e) {
                            sub.onError(e);
                        }
                    }
                });

                GraphRequest.executeBatchAsync(new GraphRequestBatch(mCurrentRequest));
            } else {
                sub.onCompleted();
            }
        }
    }
}
```
