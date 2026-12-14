---
id: algolia-search
title: Algolia Search for Project Websites
description: "Add Algolia DocSearch to a FINOS project documentation website: request search through FINOS, then configure the algolia block in Docusaurus."
---

FINOS project documentation websites are usually built with Docusaurus. Docusaurus has official support for [Algolia DocSearch](https://docusaurus.io/docs/search), a free search service for public developer documentation and technical blogs.

This page describes how a project adds DocSearch to its Docusaurus website.

## Before you start

- DocSearch is free for public technical documentation and technical blogs. Applications are usually turned down when the site is not production ready or has non-technical content. See [Who can apply?](https://docsearch.algolia.com/docs/who-can-apply).
- In exchange, keep the "Search by Algolia" logo visible. See the [DocSearch program](https://docsearch.algolia.com/docs/docsearch-program).
- DocSearch uses one Algolia application per project. See [Can I have multiple projects under the same Algolia application?](https://docsearch.algolia.com/docs/docsearch-program).

## 1. Request search through FINOS

FINOS has a central Algolia account that holds the search applications for all FINOS project websites. FINOS staff manage this account.

To add search to your project website:

1. Email [help@finos.org](mailto:help@finos.org) to request Algolia search for your site.
2. FINOS creates an Algolia application for your project in the central account.
3. FINOS provides you with the application ID, search API key, and index name.
4. Configure your Docusaurus site with these values (see below).

## 2. Configure Docusaurus

Docusaurus's classic preset includes the Algolia search theme, so no extra package is needed. Add an `algolia` block to `themeConfig` in `website/docusaurus.config.js`, using the application ID, search API key and index name that FINOS provides:

```js
themeConfig: {
  algolia: {
    // The application ID provided by Algolia
    appId: 'YOUR_APP_ID',

    // Public API key: it is safe to commit it
    apiKey: 'YOUR_SEARCH_API_KEY',

    indexName: 'YOUR_INDEX_NAME',

    // Optional: see Docusaurus docs
    contextualSearch: true,
  },
},
```

The DocSearch `apiKey` is a search-only key, so it can be shared publicly and tracked in version control. Never commit an Admin API key. See [Can I share the apiKey in my repo?](https://docsearch.algolia.com/docs/docsearch-program) and [Docusaurus Search](https://docusaurus.io/docs/search).

## 3. Crawling

The DocSearch crawler indexes your website, by default once a week. Use the Crawler interface to edit the crawler configuration, monitor crawls and start a new crawl. Docusaurus recommends its [official Docusaurus v3 crawler configuration](https://docusaurus.io/docs/search). Search does not work reliably until the site has been crawled.

## FINOS examples

These FINOS sites configure Algolia DocSearch in Docusaurus:

- [FDC3](https://github.com/finos/FDC3/blob/main/website/docusaurus.config.js) — appId `YW91L9TW76`, index `fdc3-finos`
- [CALM (architecture-as-code)](https://github.com/finos/architecture-as-code/blob/main/docs/docusaurus.config.js) — appId `87IS6TKJAE`, index `calm-finos`
- [Open Source Readiness](https://github.com/finos/open-source-readiness/blob/main/website/docusaurus.config.js) — appId `LOYCC7X3U6`, index `osr-finos`
- [FINOS Community](https://github.com/finos/community/blob/main/website/docusaurus.config.js) — appId `CTIC0AGXBA`, index `finos-community`

Each of these sites uses a different Algolia application ID.

## Other search options

Docusaurus also lists community-maintained options, such as local search. See [Docusaurus Search](https://docusaurus.io/docs/search). For example, [Morphir](https://github.com/finos/morphir/blob/main/website/docusaurus.config.js) uses local search.

See also [Project Documentation](/docs/development-infrastructure/project-documentation).
