## Download tweets from a text file

#### 1. Create a file named `tweets.txt` with the text below:
```
https://twitter.com/Twitter/status/1067955850931855361
https://twitter.com/Twitter/status/1065406263612399617
```
#### 2. Type the command into the terminal
```sh
twdl download -l tweets.txt
```

## Separate images by username

```sh
twdl download -f "#username#/#original#" \
    https://twitter.com/Twitter/status/1067955850931855361 \
    https://twitter.com/firefox/status/1204042022509850625
```

Available variables: `#tweet_id#, #original#, #username#`

## Embed metadata / data into downloaded media files

If you pass `-e` to twdl, it will use *exiftool* to write tweet and media URL to the file inside the IPTC metadata block (if possible).

```sh
twdl download -e https://twitter.com/Twitter/status/1067955850931855361
```

If you pass `-d`, it will also write any text you want to add additionally.

```sh
twdl download -d "this is an example" https://twitter.com/Twitter/status/1067955850931855361
```

If you pass `-x`, it will also save the metadata as a text file.

## Replace file date with tweet date

You can use multiple flags:

```sh
twdl download -e -t https://twitter.com/Twitter/status/1067955850931855361
```

## Disable cache
If you download a tweet, it will save the details to its cache in `%TEMP%\twdl-cache.json`.

To disable it, pass the argument: `--no-cache`:

```sh
twdl download --no-cache https://twitter.com/Twitter/status/1067955850931855361
```