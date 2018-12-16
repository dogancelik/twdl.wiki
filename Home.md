Welcome to the twdl wiki!

## Examples

### Download tweets from a text file

##### 1. Create a file named `tweets.txt` with the text below:
```
https://twitter.com/Twitter/status/1067955850931855361
https://twitter.com/Twitter/status/1065406263612399617
```
##### 2. Type the command into the terminal
```sh
twdl -l tweets.txt
```

### Embed metadata into downloaded media files

If you pass `-s` to twdl, it will use *exiftool* to write tweet and media URL to the file inside the IPTC metadata block (if possible).

```sh
twdl -s https://twitter.com/Twitter/status/1067955850931855361
```