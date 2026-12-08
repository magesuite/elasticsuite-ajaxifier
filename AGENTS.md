# MageSuite_ElasticsuiteAjaxifier

## Overview

- Module: `MageSuite_ElasticsuiteAjaxifier`
- Namespace: `MageSuite\ElasticsuiteAjaxifier`
- Package: `creativestyle/magesuite-elasticsuite-ajaxifier`
- GitLab repo: `magesuite/elasticsuite-ajaxifier`
- Project: reusable MageSuite module (optional; first built for RK-654)
- Depends on (none declared in `etc/module.xml` or `composer.json`):
  - `Magento_Catalog`, `Magento_CatalogSearch`: plugged controllers and toolbar
  - `Smile_ElasticsuiteCatalog`: fulltext product collection, layered navigation filters and slider renderer
  - `MageSuite_ContentConstructorFrontend`: image teaser plugins
  - theme-creativeshop: CSS in `src/MageSuite_ElasticsuiteAjaxifier/`, imported only when a child theme uncomments `import 'MageSuite_ElasticsuiteAjaxifier'` in `entries/category.ts`
- Admin config: MageSuite tab, section `ajaxifier`
- ACL: `MageSuite_ElasticsuiteAjaxifier::infinite_scroll`
- Config reader: `Helper/Configuration.php`

## Summary

Adds infinite scroll ("load more" / "load previous" buttons, product-tile triggers or automatic fetching) to ElasticSuite category and search result pages, and a JSON variant of those pages for any request with `?ajax=1`, returning the rendered product list, filter items and paging data. It keeps a separate full page cache entry and correct cache tags for the JSON responses, can hide content constructor image teasers in fetched pages, restores the scroll position when returning from a PDP and passes an `ajax` flag to the toolbar and slider widgets for asynchronous filtering.

## Features

### 1. JSON response for `?ajax=1` (RK-654)

- Entry: `Plugin/Framework/App/Action/HttpPostActionInterface/LoadJsonResponse.php`, after `execute()` of `Magento\Catalog\Controller\Category\View` and `Magento\CatalogSearch\Controller\Result\Index`, `etc/frontend/di.xml`, sortOrder 1
- Logic:
  - response data from `Model/ProductList.php`: `productList` (HTML of the list block), `filterItems` (attribute filters only, keyed `<requestVar>Filter`), `pageSize`, `size`, `curPage`, `returnedItems` (keyed by product id)
  - list and nav blocks are found by full action name through `Model/BlockMapping.php` (`category.products.list` / `catalog.leftnav`, `search_result_list` / `catalogsearch.leftnav`, `etc/frontend/di.xml`); other actions throw
  - sets `X-Magento-Tags` from the returned products and an `ajax` HTTP context value
  - `ajax` is removed from the request URI while rendering, so `uenc` URLs (add to cart) do not point to the JSON page (CAP-256)
  - `Plugin/Framework/App/View/PreventLayoutRenderForAjaxResponse.php` skips `renderLayout()` for search only
- Gotchas:
  - works for every request with `ajax`, independent of `ajaxifier/general/enabled`
  - the toolbar block is attached to the collection through reflection on the private `ListProduct::addToolbarBlock()`, to avoid requiring a Magento patch; renaming that method upstream breaks paging silently
  - `listFilterOptions` in the response holds the page size, which looks unintended

### 2. Full page cache key

- Entry: `Plugin/Framework/App/PageCache/Identifier/AddAjaxToCache.php`, after `Magento\Framework\App\PageCache\Identifier::getValue()`, frontend, no sortOrder
- Logic: the identifier becomes `sha1` of `[ajax flag, isSecure, URI, vary string]`
- Gotchas: it discards the original identifier, so any change Magento or another plugin makes to the identifier before it is lost; review on Magento upgrades

### 3. Infinite scroll frontend (RK-654, RK-802, NPW-103, EMT-376, IPET-3520)

- Entry: `view/frontend/layout/catalog_category_view_type_layered.xml` and `catalogsearch_result_index.xml`, block `elasticsuite_ajaxifier.init` in `before.body.end`, `ifconfig="ajaxifier/infinite_scroll/enabled"`, view model `ViewModel/Init.php`, template `init.phtml` initialising `view/frontend/web/js/infinite-scroll.js` on `body`
- Config: `ajaxifier/infinite_scroll/enabled` (default `1`), `media_breakpoint` (`(max-width: 768px)`, `0` = all widths), `trigger_prev_type` / `trigger_next_type` (`none`; `button`, next also `product_tile`), labels, `auto_fetch_next` (`1`), `auto_fetch_limit` (`0` = no limit), `observer_threshold` (`100`), `next_items_indicator` (`0`), selectors (`item_selector`, `container_selector`, `toolbar_selector`), `back_scroll_y_offset` (no default)
- Logic:
  - fetches `<page url>&ajax=1`, appends or prepends `productList`, updates the URL with `history.pushState`, triggers `contentUpdated` on the container and refreshes `form_key` inputs of new tiles
  - remembers the clicked tile link in `history.state` and scrolls back to it on return (`history.scrollRestoration = 'manual'`)
  - labels support `%c`, `%t`, `%p`, `%n`; label fields are store-view scoped (LOWA-447)
- Gotchas:
  - selectors default to theme-creativeshop markup; a different grid needs config changes
  - the module no longer outputs `rel="prev"/"next"` links; pagination links come from the theme/SEO modules (LOWA-1018 removed a duplicate, wrong one)

### 4. Hide image teasers in fetched pages (RK-802)

- Entry: `Plugin/MageSuite/ContentConstructorFrontend/Block/Component/ImageTeaser/SkipTeaserGrid.php` (around `getData('grid_teaser')`) and `.../Model/Component/ImageTeaser/SkipTeaserSlides.php` (around `getSlides()`), frontend, no sortOrder
- Config: `ajaxifier/infinite_scroll/hide_teasers`, default `1`; also requires `ajaxifier/general/enabled` and `infinite_scroll/enabled`
- Logic: only for requests with `ajax`; teasers stay on the first, non-AJAX page

### 5. Ajax flag for toolbar and slider

- Entry: `Plugin/Catalog/Block/Product/ProductList/Toolbar/AddCatalogToolbarOptions.php` (after `getWidgetOptionsJson()`), `Plugin/Smile/ElasticsuiteCatalog/Block/Navigation/Renderer/Slider/AddSliderToolbarOptions.php` (after `getJsonConfig()`, also adds `requestVar`), frontend, no sortOrder
- Config: `ajaxifier/general/enabled`, default `1`
- Logic: adds `ajax: true|false` to the widget JSON for asynchronous filtering
- Gotchas: no JS reading `ajax` or `requestVar` was found in theme-creativeshop or Smile ElasticSuite; the flag is prepared for project themes

## Known inaccuracies

- `etc/module.xml` has no sequence although the module plugs into Catalog, CatalogSearch, Smile ElasticsuiteCatalog and MageSuite ContentConstructorFrontend classes; `composer.json` requires nothing
- `etc/changelog.xml` dates 1.1.6 and 1.1.7 (EMT-162, EMT-164) `2023-03-19`; the commits are from March 2024; later changes are not in the changelog
- README still says asynchronous filters will be added "in the future"
- plugins in `etc/frontend/di.xml` have no `sortOrder` except `LoadJsonResponse`

## Tests

- `Test/Integration/Plugin/Catalog/Controller/Category/View/GettingAjaxResponseTest.php`: JSON response of search and category pages (page size, current page, item order)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-elasticsuite-ajaxifier/Test/Integration/` (run as in `mgs-cli`, needs the search engine)
- Not covered: FPC identifier, teaser hiding, the JS
