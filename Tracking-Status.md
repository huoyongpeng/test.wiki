## Api Name

Tracking Status

## Description

Get the status of the shipment. This returns a list of the shipment's statuses in chronological order. 

## Reference Url

http://open.taobao.com/docs/api.htm?apiId=22211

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
            company_code
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td>
            SF
        </td>
        <td>
        </td>
        <td>
            The name of the company
        </td>
    </tr>
    <tr>
        <td>
            mail_no
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td>
            0234233
        </td>
        <td>
        </td>
        <td>
            The shipment label
        </td>
    </tr>
    <tr>
        <td>
            cache
        </td>
        <td>
            Boolean
        </td>
        <td>
            required
        </td>
        <td>
            false
        </td>
        <td>
        </td>
        <td>
            Need to cache the
        </td>
    </tr>
    </tbody>
</table>
## Response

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
            trades
        </td>
        <td>
            TradeOrderInfoDto[]
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
        </td>
        <td>
            <ul>
                <li>Max length: 20</li>
            </ul>
        </td>
        <td>The information of orders</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            main_order_id
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            12345
        </td>
        <td></td>
        <td>The identifier of the main order</td>
    </tr>
    </tbody>
    </table>