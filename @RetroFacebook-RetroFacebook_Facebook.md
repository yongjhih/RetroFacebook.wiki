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

    public Observable<Post> getPost(String postId) {
        return Observable.create(sub -> {
            Request request = new Request(
                session,
                "/" + postId,
                null,
                HttpMethod.GET
            );
        });
    }
}
```