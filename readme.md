# Odoo Yuju connector

This module implements a connection between Yuju's platform and Odoo ERP, this will allow you 
receive products and orders from Yuju into your Odoo instance and send product quantities 
or stock updates directly to your account in Yuju platform. If you wish to know more about Yuju Apps
please refer to our website.
>https://yuju.io

### version
18.0.0

### Installation
1. This module depends on _Components Events_ which is part of [_Connector Framework_](http://odoo-connector.com/). In order to install this
module the _Components Events_ modules must be installed first. There are three ways to install _Components Events_
in your odoo instance:

    * [Download Components Events](https://www.odoo.com/apps/modules/14.0/component_event/) zip file directly from  Odoo Apps store
    and uncompress file into your odoo third party addons directory.
    * Use the button **Deploy on Odoo.sh** which is located right after below Download button in [Odoo Apps store](https://www.odoo.com/apps/modules/143.0/component_event/). 
    * Clone the repository `OCA/connector` or alternatively clone only the directories: `component` and `component_event`:
    https://github.com/OCA/connector
    
    
2. Clone or download and unzip the madkting/odoo_module into your third party addons directory. https://bitbucket.org/madkting/odoo_module/src/15.0/

3. With the developer mode activated go to Apps menu and search for yuju in the search bar. If the module cannot be
found make click on "Update Apps List" into the Apps top menu and try again. If you still having problems validate that you
uncompress the module into the right directory for addons.

4. Once you found the yuju module in the apps list make click on the "Install" button.

5. When the installation is over you must create a user and define a password for it, this user is for exclusive use of Yuju.

6. Go to Settings > Manage Access rights > Your new user and make click on "Edit".

7. Go to "Application Accesses" section and in Madkting label select "madkting_api" role then save the changes.

8. Now you are ready to go to your Yuju's account and introduce your Odoo credentials and configs in order to finish the integration.


 Authors
--
[Yuju Apps development team](https://yuju.io/)

Contributors & maintainers
--
Gerardo A Lopez Vega <gerardo.lopez@yuju.io>

### Changelog

# Version 2.9.0 (2026-12-21) Fix 'NonteType' object is not iterable in search orders

# Version 2.8.9 (2026-12-10) Fix duplicado de adjunto PDF de factura en print_invoice

# Version 2.8.8 Update on cancel actualiza argumentos

# Version 2.8.7 Update on deliver

# Version 2.8.6 Quita dependencia cachetools

# Version 2.8.5 Fix folio sin serie

# Version 2.8.4 Actualiza flujo webhooks precio

# Version 2.8.3 Agrega detalle customer and address creation

# Version 2.8.2 Actualiza busqueda por RUT en direccion de factura

# Version 2.8.1 Agrega nuevo tipo de campo en mapeos

# Version 2.8.0 Agrega funcion CRON para actualizar stock de productos x dia

# Version 2.7.0 Agrega valores por default en config

# Version 2.6.7 Agrupar Webhooks

# Version 2.6.6 Fix campo lst_price en webhook de producto, fix en pago de factura campo requerido.

# Version 2.6.5 Agrega campos marketplace_fee y seller_shipping_cost en update

# Version 2.6.4 Agrega campos fechas

# Version 2.6.3 BUG Fix creacion de atributos en producto

# Version 2.6.2 Agrega opcion para quitar campo despues del mapeo