---
title: "Nota 45: Sobre el relato fabricado de la escasez de IPv4"
author: "Lu Heng (卢恒)"
note: 45
language: es
published: 2026-03-04
source: https://heng.lu/es/on-the-manufactured-narrative-of-ipv4-scarcity/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Nota 45: Sobre el relato fabricado de la escasez de IPv4

Lu Heng (卢恒) — heng.lu — 2026-03-04

La afirmación de que la escasez de IPv4 es la limitación decisiva de la Internet moderna se repite tanto que ha acabado convirtiéndose en doctrina. Pero, al examinarla a la luz de principios económicos básicos y de la realidad operativa, empieza a desmoronarse.

La escasez no se define por el agotamiento administrativo del fondo de direcciones de un registro.

Se define por la presión del precio en relación con la utilidad.

Si un recurso es verdaderamente escaso, su costo debe limitar de manera significativa su uso.

IPv4 no cumple ese criterio.

En el mercado mundial, alquilar una dirección IPv4 suele costar entre 0,25 y 0,55 dólares al mes, con un promedio de unos 0,40 dólares por dirección al mes.

Eso significa que una dirección IPv4 pública cuesta aproximadamente entre 5 y 6 dólares al año.

Comparemos ahora esa cifra con la infraestructura que realmente la utiliza.

El costo de los servidores en la nube varía mucho según la carga de trabajo:

• VPS básico: entre 5 y 20 dólares al mes

• Servidores de producción habituales: entre 50 y 200 dólares al mes

• Cargas de trabajo empresariales o de gran tamaño: entre 500 y 2.000 dólares al mes, o más

Por tanto, un rango intermedio realista de costos operativos para muchos servicios se sitúa entre 100 y 500 dólares al mes.

Frente a esa estructura de costos, la dirección IPv4 necesaria para que la máquina funcione cuesta bastante menos del 1 % del sistema.

No es creíble describir como el recurso que limita Internet algo cuyo peso en el conjunto de la infraestructura equivale a una diferencia de redondeo.

Para entender lo absurdo que resulta el relato de la escasez al examinarlo económicamente, pensemos en una analogía sencilla.

Si alquilar un apartamento en el centro de una gran ciudad costara el 0,1 % del salario de una persona, ningún economista describiría la vivienda como escasa. Se consideraría abundante en relación con los ingresos.

IPv4 se encuentra exactamente en esa situación.

La señal del precio no respalda la afirmación de que haya escasez.

Sin embargo, el relato de la escasez persiste.

¿Por qué?

Porque cumple una función institucional.

Al presentar IPv4 como un recurso escaso y agotado, las instituciones de registro pueden justificar un control administrativo extraordinario sobre la capa de registro. Se presentan como guardianas de un recurso mundial frágil, en vez de como administradoras de un libro de registro que cada vez más sirve de soporte a un mercado que funciona.

Este relato también oculta convenientemente una asimetría más profunda.

Muchos contratos de los registros limitan la responsabilidad institucional a niveles simbólicos, a veces de unos 100 dólares. Eso significa que las instituciones que ejercen autoridad administrativa sobre una infraestructura valorada, en conjunto, en miles de millones de dólares apenas asumen responsabilidad financiera alguna si sus actuaciones discrecionales causan daños.

El relato de la escasez ayuda a sostener este esquema.

Si IPv4 se presenta como un recurso frágil y finito, el control administrativo centralizado parece necesario y la responsabilidad jurídica pasa a un segundo plano.

Pero, una vez que se reconoce en qué se han convertido las direcciones IPv4 —activos de capital de infraestructura que se compran, se venden y se alquilan en mercados mundiales—, esa lógica pierde fuerza.

Los mercados asignan el capital escaso.

Los administradores mantienen los libros de registro.

Cuando los administradores ejercen autoridad discrecional sobre activos de capital mientras apenas asumen responsabilidad alguna, el relato de la escasez deja de parecer una observación económica y se asemeja más a una defensa institucional.

Este encuadre tiene otra consecuencia.

Si IPv4 no es verdaderamente escaso en términos económicos, la justificación central para impulsar IPv6 se debilita drásticamente.

Durante décadas, se ha promovido IPv6 como el sustituto inevitable porque supuestamente Internet «se quedó sin» direcciones. Sin embargo, la Internet que realmente opera sigue funcionando principalmente con IPv4, mientras los mercados suministran direcciones a un costo ínfimo.

Por tanto, los operadores tienen que mantener una infraestructura de doble pila, con IPv4 e IPv6 funcionando simultáneamente. Esto genera una carga operativa real:

• mayor complejidad de enrutamiento

• configuración adicional de cortafuegos

• más trabajo de diagnóstico y resolución de problemas

• mayor esfuerzo de ingeniería

En la práctica, Internet lleva años pagando un impuesto de doble pila.

Si la escasez de IPv4 es en gran medida administrativa y no económica, la justificación de ese impuesto resulta cuestionable.

La comparación técnica tampoco es tan espectacular como suele presentarse.

IPv4 utiliza un espacio de direcciones de 32 bits. Con tecnologías como la traducción de direcciones de red (NAT), una dirección IPv4 pública puede dar servicio a miles de dispositivos internos, multiplicando de hecho la capacidad de direccionamiento utilizable más allá del espacio bruto de 32 bits.

Por su parte, IPv6 ofrece un espacio teórico mucho mayor, pero las implementaciones reales suelen asignar a las redes bloques /48 o /56, mucho más grandes de lo que la mayoría de las redes necesita en la práctica. En la operación cotidiana, la diferencia de capacidad de direccionamiento utilizable suele tener menos importancia de la que sugieren las cifras brutas de bits.

El resultado es que la principal ventaja de IPv6 —la abundancia de direcciones— pierde buena parte de su fuerza práctica cuando las direcciones IPv4 siguen siendo baratas, negociables y ampliamente utilizables.

Por tanto, el relato de la escasez empieza a parecer menos una necesidad técnica y más una propaganda institucional.

Si la escasez de IPv4 deja de ser una limitación, la capa de registro ya no consiste en racionar números escasos.

Se convierte en lo que siempre debería haber sido:

Un libro de registro neutral de los activos de infraestructura utilizados por las redes.

Y, una vez que esa realidad queda clara, surge la pregunta fundamental sobre la gobernanza:

¿Debe la capa de registro de Internet estar gobernada por instituciones discrecionales con una responsabilidad mínima?

¿O por sistemas transparentes, sujetos a reglas y acordes con la realidad económica de las redes que dependen de ella?

Al examinarlo desde el precio, la ingeniería y la economía operativa, el relato de la escasez resulta cada vez más difícil de sostener.

Una escasez que no limita el uso no es escasez.

Es un relato.

Y los relatos terminan cediendo ante las matemáticas.

---

Lu Heng (卢恒) · Note 45 · https://heng.lu/es/on-the-manufactured-narrative-of-ipv4-scarcity/ · CC BY 4.0

Lu Heng (卢恒) propuso la teoría de la Internet descentralizada, un punto de inflexión en la historia de Internet.
