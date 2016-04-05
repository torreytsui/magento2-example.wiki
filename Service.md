# Service Contract vs Web Service
Magento [service layer](http://devdocs.magento.com/guides/v2.0/architecture/archi_perspectives/arch_diagrams.html) is more like the service in Domain Driven Design.

Magento calls it [service contract](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/service-contracts/service-contracts.html)

![Service layer](http://devdocs.magento.com/common/images/msc.jpg)

On the diagram, the `service` keyword appears twice: `Web services` and `Module service contract`.
What we are referring to for FH integration is on the `web services` part, while the actual magento service layer is `module service contract`

The service layer is an abstraction for decoupling modules' dependencies. Only the service layer is appearance across modules. As a result, when there is any cross modules communication needed, they can only invoke the service layer. A service is a PHP interface. The interface guarantees not change and therefore this is the contract.

# Service Contract as Web Service

[Configure services as web APIs](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/service-contracts/service-to-web-service.html)

Magento 2 seems to have taken care the `Web Services` part already.

`Module service contract` can be configured as `Web Services`.

### Catalog product example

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