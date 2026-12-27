# blog
This is where I host my blog.
it is powered by [esbu](https://www.github.com/xemadp/esbu)
Hosted [here](https://xemadp.github.io/blog/)

## Build locally

Install Discount (the `markdown` command) and clone esbu beside this repository.
Run these commands from the blog directory.

```sh
./build
python3 -m http.server 8765 --bind 127.0.0.1 --directory docs
```

Open http://127.0.0.1:8765/. The generated links use the published site URL.
Set `ESBU_DIR` to use a different esbu checkout. The build uses a temporary
copy with this blog's URL and template overrides. It leaves RSS untouched.

Edit posts in `src/`. The original 23 posts were recovered from published
HTML and use raw HTML inside Markdown to preserve their formatting.
New posts can use ordinary Markdown with the same creation date comment and
a single top-level title. Append each post to `tags.txt` in chronological
order. An optional `src/name.summary` supplies the homepage excerpt for
`src/name.md` when it is the latest post.

Edit the homepage, blog list and post layout in `templates/`. Other templates
and the stylesheet come from esbu. The about, contact and library pages are
maintained directly in `docs/`.
