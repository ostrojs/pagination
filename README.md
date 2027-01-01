<div align="center">
  <h1>OstroJS Framework</h1>
  
</div>
<br />

<div align="center">
  <h3>OstroJS Pagination</h3>
  <p>Pagination Module for OstroJS</p>
</div>

<br />

<div align="center">

![][javascript-image] [![license-image]][license-url] [![nodejs-image]][npm-url]

</div>

<div align="center">
  <h3>
    <a href="https://ostrojs.com">
      Website
    </a>
   
  </h3>
</div>

 
[javascript-image]: https://img.shields.io/badge/JS-javascript-green
[javascript-url]:  "javascript"

[nodejs-image]: https://img.shields.io/badge/node-%3E%3D%2012.0.0-green
[npm-url]: https://npmjs.org/package/@ostro/pagination "npm"

[license-image]: https://img.shields.io/github/license/ostrojs/pagination
[license-url]: LICENSE.md "license"

## Length-aware pagination

Use `LengthAwarePaginator` when the data source can provide a total count. It exposes page metadata, navigation URLs and a JSON representation suitable for an API response.

```ts
const paginator = new LengthAwarePaginator(
    rows,
    totalRows,
    25,
    request.input('page'),
    { path: '/posts', pageName: 'page' },
    request,
);

return response.json(paginator.toJson());
```

The JSON object includes `current_page`, `data`, `first_page_url`, `last_page`, `links`, `next_page_url`, `prev_page_url`, `per_page`, `from`, `to` and `total`.

## Simple pagination

Use `Paginator` when counting the full data source would be expensive. Pass one extra item or call `hasMorePagesWhen(true)` when the data source can determine that another page exists.

```ts
const paginator = new Paginator(rowsIncludingOneExtra, 25, page, { path: '/posts' });
return response.json(paginator.toJson());
```

`Paginator` trims the extra item from `data` and exposes `next_page_url` only when more data is available.

