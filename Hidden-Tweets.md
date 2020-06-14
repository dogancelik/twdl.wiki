*twdl* initially uses Twitter API (faster) then it falls back to Puppeteer / Chromium (slower).

So you should probably pass your cookies to see tweets that might be
hidden from public searching so it doesn't fall back to Puppeteer.

You can pass cookies in two ways:

1. Using `TWDL_COOKIE` environment variable.
2. Passing `-k` (cookie) argument

Because cookie is a long value, I recommend that you use the environment variable method.

# Example using `TWDL_COOKIE`

```
set TWDL_COOKIE=_twitter_sess=[value];ads_prefs=[value];auth_token=[value];ct0=[value];dnt=1;external_referer=[value];guest_id=[value];kdt=[value];personalization_id=[value];remember_checked_on=[value];twid=[value];
twdl [tweet url]
```

**⚠⚠⚠ Warning: If you are using a Batch file to set the environment variable,
you need to escape `%` as `%%`, otherwise it will NOT work.**

To get your Twitter cookies, go to `twitter.com`, press <kbd>F12</kbd> or <kbd>Ctrl + Shift + K</kbd> (Firefox), go to console and type:

![copy cookie](https://user-images.githubusercontent.com/486818/84583862-94572f80-ae06-11ea-9fa4-ef32e31f058c.png)

```
copy(document.cookie);
```

The command will copy your cookies to your clipboard.