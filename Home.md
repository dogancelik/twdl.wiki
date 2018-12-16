Welcome to the twdl wiki!

## Examples

### Download tweets from a text file

##### tweets.txt
```
https://twitter.com/Twitter/status/1067955850931855361
https://twitter.com/Twitter/status/1065406263612399617
```
##### Console
```sh
twdl -l tweets.txt
```

### Embed metadata into downloaded media files

If you pass `-s` to twdl, it will use *exiftool* to write tweet and media URL to the file inside the IPTC metadata block (if possible).

```sh
twdl -s https://twitter.com/Twitter/status/1067955850931855361
```