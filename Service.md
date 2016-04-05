# Service Contract vs Web Service
Magento [service layer](http://devdocs.magento.com/guides/v2.0/architecture/archi_perspectives/arch_diagrams.html) is more like the service in Domain Driven Design.

Magento calls it [service contract](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/service-contracts/service-contracts.html)

![Service layer](http://devdocs.magento.com/common/images/msc.jpg)

On the diagram, the `service` keyword appears twice: `Web services` and `Module service contract`.
What we are referring to for FH integration is on the `web services` part, while the actual magento service layer is `module service contract`

The service layer is an abstraction for decoupling modules' dependencies. When there is any cross modules invocation needed, they can invoke the service layer. A service is a PHP interface. The interface guarantees not change and therefore this is the contract.

# Service Contract as Web Service

[Configure services as web APIs](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/service-contracts/service-to-web-service.html)

Magento 2 seems to have taken care the `Web Services` part already.

`Module service contract` can be configured as `Web Services`.

### Catalog product example

http://magento2-example.dev/rest/V1/products
```

```

[Magento/Catalog/etc/webapi.xml](https://github.com/magento/magento2/blob/develop/app/code/Magento/Catalog/etc/webapi.xml)
```xml
<?xml version="1.0"?>
<routes xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Webapi:etc/webapi.xsd">

    <!-- Product Service -->
    <route url="/V1/products" method="POST">
        <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="save"/>
        <resources>
            <resource ref="Magento_Catalog::products" />
        </resources>
    </route>
    <route url="/V1/products/:sku" method="PUT">
        <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="save" />
        <resources>
            <resource ref="Magento_Catalog::products" />
        </resources>
    </route>
    <route url="/V1/products/:sku" method="DELETE">
        <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="deleteById"/>
        <resources>
            <resource ref="Magento_Catalog::products" />
        </resources>
    </route>
    <route url="/V1/products" method="GET">
        <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="getList"/>
        <resources>
            <resource ref="Magento_Catalog::products" />
        </resources>
    </route>
    <route url="/V1/products/:sku" method="GET">
        <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="get"/>
        <resources>
            <resource ref="Magento_Catalog::products" />
        </resources>
    </route>
    ....
</routes>
```

[Magento/Catalog/Api/ProductRepositoryInterface.php](https://github.com/magento/magento2/blob/develop/app/code/Magento/Catalog/Api/ProductRepositoryInterface.php)
```php
interface ProductRepositoryInterface
{
    public function save(...);
    public function get(...);
    public function getById(...);
    public function delete(...);
    public function deleteById(...);
    public function getList(...);
}
```