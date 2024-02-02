## Activity 1

    Order Id: HWMDEMO1000
    Order Status: Created
    Order Items: any two products from catalog.
    Order Items Status: Created
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - Visa 4111 1111 1111 1111
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080

### Using XML:


```XML
<entity-engine-xml>

<OrderHeader>
    <createdBy>mark.tailor</createdBy>
    <currencyUom>USD</currencyUom>
    <entryDate>2024-02-01 15:32:29.564</entryDate>
    <grandTotal>60.00</grandTotal>
    <invoicePerShipment>Y</invoicePerShipment>
    <orderDate>2024-02-01 15:32:29.564</orderDate>
    <orderId>HWMDEMO1001</orderId>
    <orderTypeId>SALES_ORDER</orderTypeId>
    <originFacilityId>WebStoreWarehouse</originFacilityId>
    <priority>2</priority>
    <productStoreId>9000</productStoreId>
    <remainingSubTotal>60.00</remainingSubTotal>
    <salesChannelEnumId>WEB_SALES_CHANNEL</salesChannelEnumId>
    <statusId>ORDER_CREATED</statusId>
    <visitId>11125</visitId>
    <webSiteId>WebStore</webSiteId>
</OrderHeader>

<OrderItem>
    <changeByUserLoginId>mark.tailor</changeByUserLoginId>
    <isModifiedPrice>N</isModifiedPrice>
    <isPromo>N</isPromo>
    <itemDescription>Tanjiro Oversize Tee</itemDescription>
    <orderId>HWMDEMO1001</orderId>
    <orderItemSeqId>00001</orderItemSeqId>
    <orderItemTypeId>PRODUCT_ORDER_ITEM</orderItemTypeId>
    <prodCatalogId>ANIME01</prodCatalogId>
    <productId>TANJ01</productId>
    <quantity>1.000000</quantity>
    <selectedAmount>0.000000</selectedAmount>
    <statusId>ITEM_CREATED</statusId>
    <unitListPrice>0.000</unitListPrice>
    <unitPrice>30.000</unitPrice>
</OrderItem>

<OrderItem>
    <changeByUserLoginId>mark.tailor</changeByUserLoginId>
    <isModifiedPrice>N</isModifiedPrice>
    <isPromo>N</isPromo>
    <itemDescription>Kokushibo Oversize Tee</itemDescription>
    <orderId>HWMDEMO1001</orderId>
    <orderItemSeqId>00002</orderItemSeqId>
    <orderItemTypeId>PRODUCT_ORDER_ITEM</orderItemTypeId>
    <prodCatalogId>ANIME01</prodCatalogId>
    <productId>KOKO01</productId>
    <quantity>1.000000</quantity>
    <selectedAmount>0.000000</selectedAmount>
    <statusId>ITEM_CREATED</statusId>
    <unitListPrice>0.000</unitListPrice>
    <unitPrice>30.000</unitPrice>
</OrderItem>

<OrderRole>
    <orderId>HWMDEMO1001</orderId>
    <partyId>10000</partyId>
    <roleTypeId>BILL_TO_CUSTOMER</roleTypeId>
</OrderRole>

<OrderItemShipGroup>
    <carrierPartyId>UPS</carrierPartyId>
    <carrierRoleTypeId>CARRIER</carrierRoleTypeId>
    <contactMechId>10033</contactMechId>
    <isGift>N</isGift>
    <maySplit>N</maySplit>
    <orderId>HWMDEMO1001</orderId>
    <shipGroupSeqId>00001</shipGroupSeqId>
    <shipmentMethodTypeId>GROUND</shipmentMethodTypeId>
</OrderItemShipGroup>

<OrderContactMech>
    <contactMechId>10033</contactMechId>
    <contactMechPurposeTypeId>SHIPPING_LOCATION</contactMechPurposeTypeId>
    <orderId>HWMDEMO1001</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>10032</contactMechId>
    <contactMechPurposeTypeId>ORDER_EMAIL</contactMechPurposeTypeId>
    <orderId>HWMDEMO1001</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>10031</contactMechId>
    <contactMechPurposeTypeId>PHONE_SHIPPING</contactMechPurposeTypeId>
    <orderId>HWMDEMO1001</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>10034</contactMechId>
    <contactMechPurposeTypeId>BILLING_LOCATION</contactMechPurposeTypeId>
    <orderId>HWMDEMO1001</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>10031</contactMechId>
    <contactMechPurposeTypeId>PHONE_BILLING</contactMechPurposeTypeId>
    <orderId>HWMDEMO1001</orderId>
</OrderContactMech>

<OrderPaymentPreference>
    <createdByUserLogin>mark.tailor</createdByUserLogin>
    <maxAmount>60.00</maxAmount>
    <orderId>HWMDEMO1001</orderId>
    <orderPaymentPreferenceId>10001</orderPaymentPreferenceId>
    <overflowFlag>N</overflowFlag>
    <paymentMethodId>10001</paymentMethodId>
    <paymentMethodTypeId>CREDIT_CARD</paymentMethodTypeId>
    <presentFlag>N</presentFlag>
    <processAttempt>1</processAttempt>
    <statusId>PAYMENT_AUTHORIZED</statusId>
    <swipedFlag>N</swipedFlag>
</OrderPaymentPreference>

</entity-engine-xml>
```

### Results:

![image](https://github.com/Sandesh3003/foundation/assets/77960808/38c72211-1e17-4df2-9c50-cb90ea44484b)
![image](https://github.com/Sandesh3003/foundation/assets/77960808/49bee93e-4149-4086-97d8-9c8ec49efdfe)
![image](https://github.com/Sandesh3003/foundation/assets/77960808/f92ef0f6-5ddc-44cf-9c69-7f58462c677d)

## Activity 2

    Order Id: HWMDEMO1001
    Order Status: Approved
    Order Items: any two products from catalog.
    Order Items Status: Approved
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT,USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - Discover
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080

### Using XML:
```xml
<OrderHeader>
    <createdBy>mark.tailor</createdBy>
    <currencyUom>USD</currencyUom>
    <entryDate>2024-02-01 15:32:29.564</entryDate>
    <grandTotal>60.00</grandTotal>
    <invoicePerShipment>Y</invoicePerShipment>
    <orderDate>2024-02-01 15:32:29.564</orderDate>
    <orderId>HWMDEMO1000</orderId>
    <orderTypeId>SALES_ORDER</orderTypeId>
    <originFacilityId>WebStoreWarehouse</originFacilityId>
    <priority>2</priority>
    <productStoreId>9000</productStoreId>
    <remainingSubTotal>60.00</remainingSubTotal>
    <salesChannelEnumId>WEB_SALES_CHANNEL</salesChannelEnumId>
    <statusId>ORDER_APPROVED</statusId>
    <visitId>11125</visitId>
    <webSiteId>WebStore</webSiteId>
</OrderHeader>

<OrderItem>
    <changeByUserLoginId>mark.tailor</changeByUserLoginId>
    <isModifiedPrice>N</isModifiedPrice>
    <isPromo>N</isPromo>
    <itemDescription>Tanjiro Oversize Tee</itemDescription>
    <orderId>HWMDEMO1000</orderId>
    <orderItemSeqId>00001</orderItemSeqId>
    <orderItemTypeId>PRODUCT_ORDER_ITEM</orderItemTypeId>
    <prodCatalogId>ANIME01</prodCatalogId>
    <productId>TANJ01</productId>
    <quantity>1.000000</quantity>
    <selectedAmount>0.000000</selectedAmount>
    <statusId>ITEM_APPROVED</statusId>
    <unitListPrice>0.000</unitListPrice>
    <unitPrice>30.000</unitPrice>
</OrderItem>

<OrderItem>
    <changeByUserLoginId>mark.tailor</changeByUserLoginId>
    <isModifiedPrice>N</isModifiedPrice>
    <isPromo>N</isPromo>
    <itemDescription>Kokushibo Oversize Tee</itemDescription>
    <orderId>HWMDEMO1000</orderId>
    <orderItemSeqId>00002</orderItemSeqId>
    <orderItemTypeId>PRODUCT_ORDER_ITEM</orderItemTypeId>
    <prodCatalogId>ANIME01</prodCatalogId>
    <productId>KOKO01</productId>
    <quantity>1.000000</quantity>
    <selectedAmount>0.000000</selectedAmount>
    <statusId>ITEM_APPROVED</statusId>
    <unitListPrice>0.000</unitListPrice>
    <unitPrice>30.000</unitPrice>
</OrderItem>

<OrderRole>
    <orderId>HWMDEMO1000</orderId>
    <partyId>10000</partyId>
    <roleTypeId>BILL_TO_CUSTOMER</roleTypeId>
</OrderRole>

<OrderItemShipGroup>
    <carrierPartyId>UPS</carrierPartyId>
    <carrierRoleTypeId>CARRIER</carrierRoleTypeId>
    <contactMechId>10033</contactMechId>
    <isGift>N</isGift>
    <maySplit>N</maySplit>
    <orderId>HWMDEMO1000</orderId>
    <shipGroupSeqId>00001</shipGroupSeqId>
    <shipmentMethodTypeId>GROUND</shipmentMethodTypeId>
</OrderItemShipGroup>

<OrderContactMech>
    <contactMechId>10033</contactMechId>
    <contactMechPurposeTypeId>SHIPPING_LOCATION</contactMechPurposeTypeId>
    <orderId>HWMDEMO1000</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>10032</contactMechId>
    <contactMechPurposeTypeId>ORDER_EMAIL</contactMechPurposeTypeId>
    <orderId>HWMDEMO1000</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>10031</contactMechId>
    <contactMechPurposeTypeId>PHONE_SHIPPING</contactMechPurposeTypeId>
    <orderId>HWMDEMO1000</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>10034</contactMechId>
    <contactMechPurposeTypeId>BILLING_LOCATION</contactMechPurposeTypeId>
    <orderId>HWMDEMO1000</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>10031</contactMechId>
    <contactMechPurposeTypeId>PHONE_BILLING</contactMechPurposeTypeId>
    <orderId>HWMDEMO1000</orderId>
</OrderContactMech>

<OrderPaymentPreference>
    <createdByUserLogin>mark.tailor</createdByUserLogin>
    <maxAmount>60.00</maxAmount>
    <orderId>HWMDEMO1000</orderId>
    <orderPaymentPreferenceId>10001</orderPaymentPreferenceId>
    <overflowFlag>N</overflowFlag>
    <paymentMethodId>10001</paymentMethodId>
    <paymentMethodTypeId>CREDIT_CARD</paymentMethodTypeId>
    <presentFlag>N</presentFlag>
    <processAttempt>1</processAttempt>
    <statusId>PAYMENT_AUTHORIZED</statusId>
    <swipedFlag>N</swipedFlag>
</OrderPaymentPreference>

</entity-engine-xml>
```
### Results

![image](https://github.com/Sandesh3003/foundation/assets/77960808/0f77b10f-5c59-4724-ba11-8b6bd3f23d67)
![image](https://github.com/Sandesh3003/foundation/assets/77960808/0c14017f-d011-4fb3-986b-112c3460f83e)
![image](https://github.com/Sandesh3003/foundation/assets/77960808/787f9920-166c-453f-b727-5b6f9912148b)

### Activity 3


    Order Id: HWMDEMO1001
    Order Status: Cancelled
    Order Items: any two products from catalog.
    Order Items Status: Cancelled
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: FEDEX Ground
    Billing Method: COD
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080

### Activity 4

    Order Id: HWMDEMO1001
    Order Status: Completed
    Order Items: any two products from catalog.
    Order Items Status: Completed
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    307 W 200 S
    Suite 4003
    Salt Lake City, UT
    Zip: 84101
    Phone: 888.405.2667
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - AMEX
    Billing Address:
    HotWax Media Inc.
    307 W 200 S
    Suite 4003
    Salt Lake City, UT
    Zip: 84101
    Phone: 888.405.2667

    OrderShipment:

    shipmentId: HwmDemo1000

