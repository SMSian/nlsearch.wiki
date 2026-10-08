# nlsearch: building, releasing and publishing it, for free

This is the hands-on guide for the [nlsearch](https://github.com/SMSian/nlsearch)
repo: how the GitHub Actions build works, how a release gets onto the Releases
page, how to publish the docs on the wiki and as a gist, and what "making it
live" means for this project. Everything here runs on GitHub's free tier.

The same text is meant to live on the repo's wiki (Home page) and in a public
gist, so people can read it without cloning anything.

---

## 1. What a release is

A plugin only loads into the exact Elasticsearch version it was compiled
against. So every release is named

    <plugin version>-<elasticsearch version>      e.g.  0.1-alpha-9.5.5

and the tag that produces it is the same with a `v` in front:

    v0.1-alpha-9.5.5

The zip that ends up on the Releases page is `nlsearch-0.1-alpha-9.5.5.zip`.
When Elasticsearch 9.5.6 comes out you do not change any code, you push a tag
`v0.1-alpha-9.5.6` and a new release appears, built against 9.5.6.

## 2. The GitHub Actions build (CI)

Two workflow files live in `.github/workflows/`:

| file          | runs when                       | does |
|---------------|---------------------------------|------|
| `build.yml`   | every push to `main`, every PR  | `./gradlew test bundle`, keeps the zip as a build artifact for 90 days |
| `release.yml` | a tag starting with `v` is pushed | builds for the Elasticsearch version in the tag, runs the tests, creates the GitHub release and attaches the zip |

Both use the free `ubuntu-latest` runner, JDK 21 from `actions/setup-java`, and
`gradle/actions/setup-gradle` so the dependency cache is reused between runs.

Cost: GitHub Actions is free without limits for public repositories. For a
private repository the free plan includes 2,000 minutes a month; one build of
this plugin takes about 3 minutes.

Nothing has to be configured for this. The workflows use the `GITHUB_TOKEN`
that GitHub creates for every run; the release workflow asks for
`permissions: contents: write` so that token may create releases. There is no
secret to add.

### Turning it on the first time

1. Push the repo to GitHub (already done, `main` branch).
2. Open the repo on github.com, go to the **Actions** tab. If GitHub asks
   "Workflows aren't being run on this repository", click **I understand my
   workflows, go ahead and enable them**. Public repos usually have this on
   already.
3. Settings -> Actions -> General -> Workflow permissions: **Read and write
   permissions** must be selected (it is the default for new repos). The
   release job needs it to create releases.

### Watching a build

Actions tab -> pick the run -> the `build` job shows every step. The zip is at
the bottom of the run page under "Artifacts".

## 3. Making a release

From your machine, on the `main` branch, with everything committed:

```bash
git tag v0.1-alpha-9.5.5
git push origin v0.1-alpha-9.5.5
```

That is all. Within a few minutes the Releases page
(https://github.com/SMSian/nlsearch/releases) shows "nlsearch 0.1-alpha for
Elasticsearch 9.5.5" with `nlsearch-0.1-alpha-9.5.5.zip` attached and release
notes generated from the commits. Tags containing `alpha`, `beta` or `rc` are
marked as pre-releases automatically.

Anyone can then install the plugin straight from that URL:

```bash
bin/elasticsearch-plugin install https://github.com/SMSian/nlsearch/releases/download/v0.1-alpha-9.5.5/nlsearch-0.1-alpha-9.5.5.zip
```

### Releasing for another Elasticsearch version

```bash
git tag v0.1-alpha-9.5.6
git push origin v0.1-alpha-9.5.6
```

The workflow takes the last part of the tag as the Elasticsearch version and
passes it to Gradle (`-PesVersion=9.5.6`). If that version does not compile
against the plugin, the release fails and the Actions log tells you why.

### Bumping the plugin version

The default plugin version is in `build.gradle` (`version = ... '0.1-alpha'`).
The release workflow overrides it from the tag (`-PpluginVersion=0.1-alpha`),
so a tag `v0.2-9.5.5` releases as 0.2 without editing anything. Update the
default in `build.gradle` too when you move on, so local builds match.

### If you would rather do it by hand

Build locally (`./gradlew bundle`), then on GitHub: Releases -> **Draft a new
release** -> choose or create the tag `v0.1-alpha-9.5.5` -> title
"nlsearch 0.1-alpha for Elasticsearch 9.5.5" -> drag
`build/distributions/nlsearch-0.1-alpha-9.5.5.zip` into the assets box -> tick
"pre-release" -> Publish. A ready-built copy of that zip is next to this file in
your Downloads folder.

### Deleting a bad release

Releases page -> the release -> Delete. Then delete the tag:
`git push origin :refs/tags/v0.1-alpha-9.5.5` and `git tag -d v0.1-alpha-9.5.5`.
Push the tag again after fixing things.

## 4. The wiki

The wiki is a separate git repository next to the main one. GitHub only creates
it when the first page is made through the website, so:

1. Open https://github.com/SMSian/nlsearch/wiki and click **Create the first
   page**. Call it `Home`, paste this document, save. (Ready-made pages are in
   `~/Downloads/nlsearch-wiki/`: `Home.md`, `Installing.md`,
   `Chat-bots-and-sessions.md`, `Troubleshooting.md`. Once the first page
   exists you can push that whole folder with git, see step 2.)
2. From then on it can be edited either on the website or with git:

   ```bash
   git clone git@github.com:SMSian/nlsearch.wiki.git
   cd nlsearch.wiki
   # edit Home.md, add pages like Installing.md, Chat-bots.md ...
   git add . && git commit -m "update" && git push
   ```

   Every `.md` file becomes a page; the file name is the page title.

Settings -> General -> Features -> **Wikis** has to be ticked (it is by
default) and, if you want only you to edit it, tick "Restrict editing to
collaborators only". Reading is public for a public repo.

Suggested pages: `Home` (this guide), `Installing`, `Settings and providers`,
`Chat bots and sessions`, `Troubleshooting`.

## 5. The gist

A gist is a stand-alone page for one or more files, good for sharing this
guide as a link.

1. Go to https://gist.github.com (signed in).
2. File name: `nlsearch-release-guide.md`. Paste this document.
3. Choose **Create public gist** so anyone with the link, or searching, can
   see it. ("Secret" gists are readable by anyone with the link but not listed.)
4. Copy the URL and put it in the repo README and the wiki Home page so people
   find it.

A gist is also a git repository (`git clone https://gist.github.com/<id>.git`),
so it can be updated with git the same way as the wiki.

## 6. Making it live, start to finish

In order:

1. **Code on GitHub**: `main` holds the plugin source, build files, README,
   Bruno collection and the two workflows. Nothing else; local Elasticsearch,
   Ollama, build output and IDE files are ignored by `.gitignore`.
2. **CI green**: the `build` workflow passes on `main` (Actions tab).
3. **Release**: push the tag `v0.1-alpha-9.5.5`; check the Releases page shows
   the zip.
4. **README points at it**: the install command in the README uses the release
   URL, so it works the moment the release exists.
5. **Wiki**: create the Home page with this guide; add more pages as needed.
6. **Gist**: public gist with this guide, link it from the README.
7. **Tell people**: the repo description and topics (Settings -> General ->
   Topics: `elasticsearch`, `elasticsearch-plugin`, `langchain4j`, `ollama`,
   `natural-language`, `chatbot`) make it findable on GitHub search.

For someone to use it they need: Elasticsearch 9.5.5, the zip from the
release, and a model (Ollama with `qwen2.5-coder:7b` works out of the box, or
an API key for OpenAI, Anthropic or Gemini in `elasticsearch.yml`). The README
has the three commands.

## 7. Local build, for reference

```bash
git clone git@github.com:SMSian/nlsearch.git
cd nlsearch
./gradlew test            # unit tests
./gradlew bundle          # build/distributions/nlsearch-0.1-alpha-9.5.5.zip
./gradlew bundle -PesVersion=9.5.4   # for another Elasticsearch version
```

Needs JDK 21 or newer on the machine that builds; the plugin itself runs on the
JDK bundled with Elasticsearch.
