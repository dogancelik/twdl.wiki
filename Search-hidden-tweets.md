When using Twitter API, you should probably pass your cookies too, to see tweets that are hidden from public searching.

You can pass cookies in two ways:

1. Using `TWDL_COOKIE` environment variable.
2. Passing `-k` (cookie) argument

Because cookie value is a long value, I recommend that you use the environment variable.

# Example using `TWDL_COOKIE`

```
set TWDL_COOKIE=_twitter_sess=[value];ads_prefs=[value];auth_token=[value];ct0=[value];dnt=1;external_referer=[value];guest_id=[value];kdt=[value];personalization_id=[value];remember_checked_on=[value];twid=[value];
twdl [tweet url]
```

To get your Twitter cookies, go to `twitter.com`, press <kbd>F12</kbd> or <kbd>Ctrl + Shift + K</kbd> (Firefox), go to console and type:

![copy cookie](https://user-images.githubusercontent.com/486818/84583862-94572f80-ae06-11ea-9fa4-ef32e31f058c.png)

```
copy(document.cookie);
```

The command will copy your cookies to your clipboard.