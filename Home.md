Welcome to the mailcertificado wiki!

![Esquema](https://i.ibb.co/18ts6FY/mailcertificado.jpg)


El ERP tiene instalado la librería mailcertificado, esta es una api para contactar con un web service llamado mailcertificado. Cuando mandamos un mensaje, la api lo envía al web service, este nos responde el resultado de la transacción y un id en caso de que haya ido bien. El WS gestiona los envíos y nos informa de si el cliente ha recibido y ha leido el email. Esto lo hace mediante otro WS llamado mailcertificado-notificaciones. El ERP se conecta cada x tiempo y recupera las notificaciones que hay.