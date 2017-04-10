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
        <th width="10%">Example</th>
        <th width="12%">Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>
            trace_list
        </td>
        <td>
            TransitStepInfo[]
        </td>
        <td></td>
        <td>The list of the status information</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            status_time
        </td>
        <td>String</td>
        <td>2017-03-01 01:00:00</td>
        <td>The time of the status changed.</td>
    </tr>
<tr>
        <td>
            <span>└</span>
            status_time
        </td>
        <td>String</td>
        <td>2017-03-01 01:00:00</td>
        <td>The time of the status changed.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            status_desc
        </td>
        <td>String</td>
        <td>Arrive Hangzhou.</td>
        <td>The description of the status.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            action
        </td>
        <td>String</td>
        <td>ARRIVE</td>
        <td>The main action of this status.</td>
    </tr>
<tr>
        <td>
            <span>└</span>
            node_description
        </td>
        <td>String</td>
        <td>ARRIVE</td>
        <td>The address of the transition place.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            time
        </td>
        <td>String</td>
        <td>2017-03-01 05:00:00</td>
        <td>The time of the status changed.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            desc
        </td>
        <td>String</td>
        <td></td>
        <td>The description of this changed status.</td>
    </tr>
    </tbody>
    </table>