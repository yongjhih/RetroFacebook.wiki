## @RetroFacebook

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
import activefacebook.v4.RetroFacebook;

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
        //).map(response -> Post.create(response));
        ).map(response -> Post.builder().jsonObject(response.getJSONObject()).build());
        //).map(response -> LoganSquare.parse(response.getJSONObject().toString(), AutoFacebook_Post.class));
        //).map(response -> Post.create(response.getJSONObject()));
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

## @AutoFacebook, @AutoFacebookField

@AutoFacebook to logansquare.@JsonObject.

@AutoFacebookField to logansquare.@JsonField.

```java
@AutoFacebook
abstract class Post {
    @Nullable
    public abstract String id();

    @Nullable
    @AutoFacebook.Field(name = "is_hidden")
    public abstract Boolean isHidden();

    @AutoFacebook.Builder
    public abstract static class Builder {
        public abstract Builder id(String id);
        public abstract Builder isHidden(Boolean isHidden);

        public abstract Builder jsonObject(JSONObject jsonObject); // Facebook SDK v4
        //public abstract Builder graphObject(GraphObject graphObject); // Facebook SDK v3
        public abstract Post build();
    }

    public static Builder builder() {
        return new AutoFacebook_Post.Builder();
    }
}
```

LoganSquare:

```java
@JsonObject
public class AutoFacebook_Post {
    @JsonField
    String id;
    @JsonField(name = "is_hidden")
    Boolean isHidden;

    public String id() {
        return id;
    }

    @JsonField(name = "is_hidden")
    public Boolean isHidden() {
        return isHidden;
    }

    static final class Builder implements Post.Builder {
        private JSONObject jsonObject;
        // ...
        Builder() {
        }
        @Override
        public Post.Builder jsonObject(JSONObject jsonObject) {
            this.jsonObject = jsonObject;
            return this;
        }
        @Override
        public Post build() {
            if (jsonObject != null) {
                return LoganSquare.parse(jsonObject.toString(), AutoFacebook_Post.class);
            } else {
                // ...
            }
        }
    }
}
```

## @AutoJson in the future instead of non-lazy LoganSquare

Inspired by jq. To fork LoganSquare, make it lazy and autovalue.

```java
@AutoJson
abstract class JsonPost {
    abstract String message();
    @AutoJsonField(name = ".data.picure") // if specific field name.
    abstract String picture();
}
```

## Appendix: API: me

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

## Test environment

* Robolectric
* mockito
* truth, assertj
