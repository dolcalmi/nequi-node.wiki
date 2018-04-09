## Servicios
* [Pagos con notificación](Pagos-con-notificación)

## Configuración Producción

``` js
import nequi from 'nequi';

const nequiClient = nequi('Your Access Key', 'Your Secret Key', 'Your API Key');

// Valor por defecto: nequi-node.
nequiClient.setClientId('myapp-nequi'); 

// o la url provista por Nequi
nequiClient.setHost('kksofdo2af.execute-api.us-east-1.amazonaws.com');

// o el ambiente definido por Nequi
nequiClient.setEnvironment('prod');
```

