# Servicios
* [Pagos con notificación](Pagos-con-notificación)

# Configuración Producción

``` js
import nequi from 'nequi';

const nequiClient = nequi('Your Access Key', 'Your Secret Key', 'Your API Key');

nequiClient.setClientId('my-custom-client-id'); // default is nequi-node
nequiClient.setHost('kksofdo2af.execute-api.us-east-1.amazonaws.com'); // o la url provista por Nequi
nequiClient.setEnvironment('prod');
```

