Publishing and editing _GitHub_ pages.

https://developer.github.com/v3/repos/pages

<a name="table-of-contents"></a>

- [Enable](#enable)
  * [`Page`](#type-page)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## Enable

__<a name="type-enablepages">`EnablePages`</a>__: Options to enable pages.


|  Name  |      Type       |                                        Description                                         | Default  |
| ------ | --------------- | ------------------------------------------------------------------------------------------ | -------- |
| branch | <em>string</em> | The branch, either `master` or `gh-pages`.                                                 | `master` |
| path   | <em>string</em> | When setting branch to master, this can be set to `/docs`,<br/>otherwise it has to be `/`. | `/docs`  |

<details>
<summary>Show Return Type</summary>

__<a name="type-page">`Page`</a>__: The enabled page object.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>url*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>https://api.github.com/repos/github/developer.github.com/pages</code>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>status*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>built</code>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>cname*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>developer.github.com</code>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>custom_404*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>false</code>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>html_url*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>https://developer.github.com</code>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>source*</strong></td>
  <td><em>{ branch: string, directory: string }</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

The source.
```json
"source": {
  "branch": "master",
  "directory": "/"
}
```
  </td>
 </tr>
</table>
</details>
