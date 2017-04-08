## Api Name

taobao.omniorder.store.sdtconsign

## Api Description

Tells the carrier(Cainiao) come to the store and collect the packages for shipment.

## Request Parameter


<table>
    <thead>
    <tr>
        <th width="15%">Name</th>
        <th width="15%">Data Type</th>
        <th width="6%">Required</th>
        <th width="10%">Default Value</th>
        <th width="10%">Example</th>
        <th width="12%">Restriction</th>
        <th width="12%">Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>
            package_id
        </td>
        <td>
            Number
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            12345
        </td>
        <td></td>
        <td>The identifier of the package</td>
    </tr>
    </tbody>
</table>

## Response

```javascript
{
    "omniorder_store_sdtconsign_response":{
        "err_code":"123",
        "message":"something is wrong."
    }
}
```