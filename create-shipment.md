## Api Name (POST)

taobao.omniorder.store.getconsignmailcode

(This is actually a post api, don't know why it's named this way. )

## 

<p>Create a shipment and returns the shipment label and manifest document. </p>

## Parameters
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
            store_id
        </td>
        <td>
            Number
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            1
        </td>
        <td></td>
        <td>The identifier of the store</td>
    </tr>
    <tr>
        <td>
            sender_contact
        </td>
        <td>
            String
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
            +86 13612345678
        </td>
        <td></td>
        <td>The phone number of consignor, in case you don't have that, use store's office phone number instead.</td>
    </tr>
    <tr>
        <td>
            channel
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            TB
        </td>
        <td></td>
        <td>The commodities channel, eg. TB(Taobao), TM(Tmall), EBAY(ebay), OTHERS, in your case, use "OTHERS"</td>
    </tr>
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
    <tr>
        <td>
            <span>└</span>
            sub_orders
        </td>
        <td>
            TradeOrderDetailDto[]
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
        <td>The information of the sub orders.</td>
    </tr>
    <tr>
        <td>
            &nbsp;&nbsp;
            <span>└</span>
            items
        </td>
        <td>
            TradeItemInfoDto[]
        </td>
        <td>
            optional for Tmall or Taobao, required for others.
        </td>
        <td></td>
        <td>
        </td>
        <td>
            <ul>
                <li>Max length: 20</li>
            </ul>
        </td>
        <td>The information of the merchandise.</td>
    </tr>
    <tr>
        <td>
            &nbsp;&nbsp;
            &nbsp;&nbsp;
            <span>└</span>
            amount
        </td>
        <td>
            Number
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
            1000
        </td>
        <td></td>
        <td>The unit price of the merchandise.(one-hundredth RMB)</td>
    </tr>
    <tr>
        <td>
            &nbsp;&nbsp;
            &nbsp;&nbsp;
            <span>└</span>
            count
        </td>
        <td>
            Number
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
            1
        </td>
        <td></td>
        <td>The quantity of the merchandise.</td>
    </tr>
    <tr>
        <td>
            &nbsp;&nbsp;
            &nbsp;&nbsp;
            <span>└</span>
            item_id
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
        <td>The identifier of the merchandise.</td>
    </tr>
    <tr>
        <td>
            &nbsp;&nbsp;
            &nbsp;&nbsp;
            <span>└</span>
            name
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            Nike 750 Sneaker
        </td>
        <td></td>
        <td>The name of the merchandise.</td>
    </tr>
    <tr>
        <td>
            &nbsp;&nbsp;
            &nbsp;&nbsp;
            <span>└</span>
            volumn
        </td>
        <td>
            Number
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
            2
        </td>
        <td></td>
        <td>The volume of the merchandise, unit of volume: liter</td>
    </tr>
    <tr>
        <td>
            &nbsp;&nbsp;
            &nbsp;&nbsp;
            <span>└</span>
            weight
        </td>
        <td>
            Number
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
            3
        </td>
        <td></td>
        <td>The weight of the merchandise, unit of weight: gram.</td>
    </tr>
    <tr>
        <td>
            &nbsp;&nbsp;
            <span>└</span>
            sub_order_id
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
        <td>The identifier of the sub order. Should the main order contains only on sub order, the identifier of the sub order is the same with main order.</td>
    </tr>
    <tr>
        <td>
            receiver
        </td>
        <td>
            ReceiverDto
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
        </td>
        <td></td>
        <td>The information of consignee</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            address
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            WENYI ROAD No. 969
        </td>
        <td></td>
        <td>Detailed address of the consignee.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            city_name
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            Shanghai
        </td>
        <td></td>
        <td>The city name of the consignee.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            district_name
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            YUHANG District
        </td>
        <td></td>
        <td>The district name of the consignee.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            mobile
        </td>
        <td>
            String
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
            +86 18626899123
        </td>
        <td></td>
        <td>The mobile phone number of the consignee. You need provide at least one of {mobile, phone}.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            phone
        </td>
        <td>
            String
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
            +86 057185533455
        </td>
        <td></td>
        <td>The phone number of the consignee.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            pro_name
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            ZHEJIANG Province
        </td>
        <td></td>
        <td>The province name of the consignee.</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            receiver_name
        </td>
        <td>
            String
        </td>
        <td>
            required
        </td>
        <td></td>
        <td>
            Jason Bourne
        </td>
        <td></td>
        <td>The name of the consignee</td>
    </tr>
    <tr>
        <td>
            <span>└</span>
            street_name
        </td>
        <td>
            String
        </td>
        <td>
            optional
        </td>
        <td></td>
        <td>
            CANGQIAN
        </td>
        <td></td>
        <td>The street name of consignee(buyer)'s address</td>
    </tr>
    </tbody>
</table>

### Request Example
```javascript
{
   "store_id":"1",
   "sender_contact":"13612345678",
   "channel":"TB",
   "trades":[
      {
         "main_order_id":"12345",
         "sub_orders":[
            {
               "items":[
                  {
                     "amount":"100000",
                     "count":"2",
                     "item_id":"12345",
                     "name":"Nike 750 Sneaker",
                     "volumn":"2",
                     "weight":"3"
                  }
               ],
               "sub_order_id":"12345"
            }
         ]
      }
   ],
   "receiver":{
      "address":"WENYI ROAD No. 969",
      "city_name":"HANGZHOU",
      "district_name":"YUHANG District",
      "mobile":"13512345678",
      "phone":"88888888",
      "pro_name":"ZHEJIANG Province",
      "receiver_name":"Jason Bourne",
      "street_name":"CANGQINAG Street"
   }
}
```

## Response
<table class="table-bordered">
    <thead>
    <tr>
        <th width="20%">Name</th>
        <th width="15%">Data Type</th>
        <th width="6%">Required</th>
        <th width="12%">Example</th>
        <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>result</td>
        <td>Result</td>
        <td>1</td>
        <td>result</td>
    </tr>
    <tr>
        <td><span style="color:#d0d0d0">└</span>
            err_code</td>
        <td>String</td>
        <td>200</td>
        <td>code</td>
    </tr>
    <tr>
        <td><span style="color:#d0d0d0">└</span>
            data</td>
        <td>GetStoreConsignCodeResponse</td>
        <td>1234</td>
        <td>The information of the consignment.</td>
    </tr>
    <tr>
        <td>&nbsp;&nbsp;
            <span style="color:#d0d0d0">└</span>
            mail_no</td>
        <td>String</td>
        <td>123456</td>
        <td>Shipment label</td>
    </tr>
    <tr>
        <td>&nbsp;&nbsp;
            <span style="color:#d0d0d0">└</span>
            package_id</td>
        <td>String</td>
        <td>234567</td>
        <td>The identifier of the package.</td>
    </tr>
    <tr>
        <td>&nbsp;&nbsp;
            <span style="color:#d0d0d0">└</span>
            print_data</td>
        <td>String</td>
        <td>{}</td>
        <td>The information to print.</td>
    </tr>
    <tr>
        <td><span style="color:#d0d0d0">└</span>
            message</td>
        <td>String</td>
        <td></td>
        <td>The description of the response.</td>
    </tr>
    </tbody>
</table>

### Response Example
```javascript
{
    "omniorder_store_getconsignmailcode_response":{
        "result":{
            "err_code":"200",
            "data":{
                "mail_no":"123456",
                "package_id":"234567",
                "print_data":"{}"
            },
            "message":"null"
        }
    }
}
```