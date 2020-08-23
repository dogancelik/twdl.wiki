# Download a set of tweets with metadata

```js
const twdl = require('twdl');

const tweetUrls = [ /* … */ ];

const options = {
	embed: true
};

await twdl.downloadUrls(tweetUrls, options);

console.log('Finished');
```