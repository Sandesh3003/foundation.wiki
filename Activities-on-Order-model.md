# Activity 1:

## Using XML:
1. Creating Order (Data feed in OrderHeader):

```xml
<OrderHeader
    orderId="HWMDEMO1000"
    statusId="ORDER_CREATED"
    orderTypeId="SALES_ORDER"
/>
```

![image](https://github.com/Sandesh3003/foundation/assets/77960808/451fca5a-2a96-419c-b9b2-78ee853ad8ba)

2. Inserting Order Items (Data feed in OrderItem):

```xml
<OrderItem>
    <orderId>HWMDEMO1000</orderId>
    <orderItemSeqId>0001</orderItemSeqId>
    <productId>GZ-1000</productId>
</OrderItem>

<OrderItem>
    <orderId>HWMDEMO1000</orderId>
    <orderItemSeqId>0002</orderItemSeqId>
    <productId>GZ-2644</productId>
</OrderItem>
```

![image](https://github.com/Sandesh3003/foundation/assets/77960808/d3c096cb-4632-4ac5-b98a-c0d7959beb1b)

