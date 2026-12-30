# `news-reader`

`news-reader` is a tool to read the latest Redrose Linux news, inspired by Gentoo. It is written in C (originally in Nim).

## Usage

To read the latest article, simply run `news-reader`. If you want to read a specific article, set the URL as the second argument, however in shells you will likely have to use backslashes due to the syntax:

```bash
news-reader 2026\(29.12\)
```

You can also use an URL as the first argument.

To set the prefix URL use the `NEWS_READER_OVBERRIDE_URL`. This typo will hopefully be fixed in a later release.

## Usage (maintainers)

To create a new article, clone the github repo https://github.com/redroselinux/news-reader and go to the `news/` directory. Create a new file in the `yyyy(d.m)` format and set the URL of that file (raw) in `news/latest`.

The syntax of an article:

```
TITLE: My article
ACTION-NEEDED: false

;
My article content!
;
```

## Library

With `news-reader` installed, you also have `/usr/include/news-reader`.

### API

The API requires no libc.

- `news-reader/url.h`
  - `static void news_reader_set_url(const char* url)`: set base URL for articles
  - `static void news_reader_latest_url(char* result)`: get URL of the `latest` file (URL MUST BE SET)
  - `static void news_reader_article(const char* name, char* result)`: get URL of article based on name (URL MUST BE SET)
- `news-reader/parse.h`
  - `NewsReaderArticle`: struct that is used for organising results of parsing
  - `static int news_reader_parse_article(short* action_needed, char* title, char* body, const char* data)`: parse article and write data into provided pointers

Note: `short` is used for bools so that no external headers are included.

If you want to see the library in action, check out the source for the official client at https://github.com/redroselinux/news-reader/blob/master/src/news-reader.c.

## Building from source

As in many Redrose Linux tools, you use the `make_car_package.sh` script. Building requires GCC or another C compiler and make installed.
