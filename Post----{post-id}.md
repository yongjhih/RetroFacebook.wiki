https://developers.facebook.com/docs/graph-api/reference/v2.3/post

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
        return Observable.create(sub -> {
            GraphRequest.executeBatchAsync(
                new GraphRequestBatch(
                    new GraphRequest.newGraphPathRequest(
                        AccessToken.getCurrentAccessToken,
                        "/" + postId,
                        new GraphRequest.Callback() {
                            @Override
                            public void onCompleted(GraphResponse response) {
                                try {
                                    sub.next(Post.create(response));
                                    GraphRequest nextRequest = response.getRequestForPagedResults(GraphResponse.PagingDirection.NEXT);
                                    if (nextRequest != null) {
                                    } else {
                                        sub.onComplete
                                    }
                                 } catch (Throwable e) {
                                     sub.onError(e);
                                 }
                            }
                        }
                    )
                )
            );
        });
    }
}
```