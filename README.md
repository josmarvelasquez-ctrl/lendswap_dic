# LendSwap · Correos de diciembre

Correos HTML, banners y SMS de cobranza para LendSwap México (diciembre 2026).

## Estructura

```
banners/                 GIF animados (los HTML los cargan solos desde aquí)
correos/navidad/         Correo navideño general
correos/quincena/        9 correos de quincena: 3 tonos x 3 tramos de mora
sms/                     SMS y asuntos de correo de quincena (xlsx)
```

## Cómo cargan los banners

Cada HTML apunta a su GIF con una URL pública fija a un commit de este repo, por ejemplo:

```
https://raw.githubusercontent.com/josmarvelasquez-ctrl/lendswap_dic/a0e5a18607c42fad860e3b64d00ca4f287d0be51/banners/banner_quincena_tonoA.gif
```

Carga desde ya, no depende de ningún merge y no hay que reemplazar nada antes de enviar. Si cambias un GIF, súbelo y cambia en los HTML el código del commit por el nuevo (o por `main` cuando la carpeta `banners/` ya esté en main). El repo tiene que seguir siendo público para que las imágenes se vean.

El banner va a mitad del cuerpo (después del saludo y el primer párrafo, antes del monto) y lleva link a métodos de pago.

## Correos de quincena

| Tono | Tramo | Archivo | Banner |
|---|---|---|---|
| A | Preventiva (-2 a 0) | quincena_tonoA_ck1-ck2_prev.html | banner_quincena_tonoA.gif |
| A | Temprana (1 a 19) | quincena_tonoA_ck1-ck2_temp.html | banner_quincena_tonoA.gif |
| A | Avanzada (20+) | quincena_tonoA_ck1-ck2_adv.html | banner_quincena_tonoA.gif |
| B | Preventiva | quincena_tonoB_ck3_prev.html | banner_quincena_tonoB.gif |
| B | Temprana | quincena_tonoB_ck3_temp.html | banner_quincena_tonoB.gif |
| B | Avanzada | quincena_tonoB_ck3_adv.html | banner_quincena_tonoB.gif |
| C | Preventiva | quincena_tonoC_ck4_prev.html | banner_quincena_tonoC.gif |
| C | Temprana | quincena_tonoC_ck4_temp.html | banner_quincena_tonoC.gif |
| C | Avanzada | quincena_tonoC_ck4_adv.html | banner_quincena_tonoC.gif |

El cliente nunca ve el segmento: solo cambia el tono.

## Tono

Cercano y mexicano: Navidad, posadas, quincena, aguinaldo y ponerse al día. Sin amenazas (nada de "acción requerida", comisiones por cobranza ni historial crediticio). Las ofertas de 20+ días no cambian: 40% + 2 cuotas de 30% (`@info_10`) o 50% y el resto antes de fin de mes (`@info_8`).

## Variables

`@nombre`, `@saldo_de_deuda`, `@fecha_vencimiento`, `@dias_de_mora`, `@info_7` (contrato), `@info_8` (50%), `@info_9` (vigencia de la oferta), `@info_10` (40%).
