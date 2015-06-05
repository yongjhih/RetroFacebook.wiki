ref. https://developers.facebook.com/docs/graph-api/reference/v2.3/post

Facebook Android SDK v3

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

Facebook Android SDK v4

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
                    AccessToken.getCurrentAccessToken(),
                    "/" + postId, /* GraphRequest.Callback */ null // setCallback
                )
            )
        ).map(response -> Post.create(response));
    }

    public class OnSubscribeGraphResponse implements Observable.OnSubscribe<GraphResponse> {
        public GraphRequest request;

        public OnSubscribeGraphResponse(GraphRequest request) {
            this.request = request;
        }

        @Override
        public void call(final Subscriber<? super GraphResponse> sub) {
            if (request != null) {
                request.setCallback(new GraphRequest.Callback() {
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
                                request = response.getRequestForPagedResults(GraphResponse.PagingDirection.NEXT);

                                if (request != null) {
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

                GraphRequest.executeBatchAsync(new GraphRequestBatch(request));
            } else {
                sub.onCompleted();
            }
        }
    }
}
```

## me

Facebook Android SDK v4:

```java
GraphRequest request = GraphRequest.newMeRequest(
        accessToken,
        new GraphRequest.GraphJSONObjectCallback() {
            @Override
            public void onCompleted(
                   JSONObject object,
                   GraphResponse response) {
                // Application code
            }
        });
Bundle parameters = new Bundle();
parameters.putString("fields", "id,name,link");
request.setParameters(parameters);
request.executeAsync();
```

## AutoJson, JSONObject

Inspired by jq. To fork LoganSquare, make it lazy and autovalue.

```java
@AutoJson
abstract class JsonPost {
    JsonField(name = ".message")
    abstract String message();
    JsonField(name = ".data.picure")
    abstract String picture();
}
```
