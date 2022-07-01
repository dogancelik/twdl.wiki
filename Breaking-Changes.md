# v2.6.0+

This breaking change is for library users only.  
In this version, I updated `downloadUrlFn` function arguments:

```js
// Previously
downloadUrlFn(mediaUrl, tweetUrl, mediaData, options)
// Now
downloadUrlFn(mediaUrl, tweetData, mediaData, options)
```

Interface for `tweetData`:

```ts
export interface TweetData {
	originalUrl: string;
	finalUrl: string;
	username: string;
}
```

`downloadUrlFn` now returns this object:

```ts
export interface DownloadStatus {
	status: string;
	errors: [string, Error][];
	mediaUrl: string;
	tweetUrl: string;
}
```