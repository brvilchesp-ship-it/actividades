# Parte 1: Organización y nomenclatura

1-Problema: El nombre(tabla1) es demasiado genérico y no permite identificar qué información almacena la tabla.

Nombre propuesto: tbl_clientes

Explicación: tbl_clientes permite identificar que se trata de una tabla relacionada con los clientes. Además, utiliza el prefijo tbl_ para mantener una nomenclatura ordenada y consistente en la base de datos.

2-Problema: El nombre(datosx) no describe qué tipo de información almacena.

Nombre propuesto: tbl_productos

Explicación: tbl_productos permite identificar claramente que la tabla almacena información relacionada con los productos de TecnoStore

3-Problema: El nombre(clientes2026) está asociado específicamente al año 2026. Esto puede generar problemas si la información debe mantenerse durante otros años.

Nombre propuesto: tbl_clientes_historico

Explicación: tbl_clientes_historico permite identificar que la tabla contiene información histórica de clientes sin limitar su nombre a un año específico.

4-Problema: El nombre(user1) es poco descriptivo y no permite identificar claramente qué representa el objeto.

Nombre propuesto: tbl_usuarios

Explicación: tbl_usuarios permite identificar fácilmente que se trata de una tabla que almacena información relacionada con los usuarios del sistema.

5-Problema: El nombre(prueba) es ambiguo y no permite conocer cuál es la finalidad de la tabla.

Nombre propuesto: tbl_ventas

Explicación: tbl_ventas permite identificar claramente que la tabla contiene información relacionada con las ventas realizadas en TecnoStore.

6-Problema: El nombre(indice1) no indica sobre qué tabla o columnas trabaja el índice.

Nombre propuesto: idx_ventas_cliente

Explicación: idx_ventas_cliente permite identificar que se trata de un índice relacionado con la información de clientes dentro de las ventas. El prefijo idx_ también permite diferenciarlo de otros objetos de la base de datos.


# Parte 2: Estrategia de respaldo
Actualmente TecnoStore realiza respaldos ocasionales y los almacena en el mismo servidor.

¿Cada cuánto realizaría un respaldo?

Realizaría un respaldo completo una vez al día, preferentemente durante un horario de baja actividad del sistema.
Además, antes de realizar cambios importantes en la base de datos, realizaría un respaldo adicional para contar con un punto de recuperación previo a la modificación.

¿Dónde almacenaría los respaldos?

No almacenaría los respaldos en el mismo servidor donde funciona la base de datos.
Los almacenaría en un servidor de respaldo independiente o en un almacenamiento externo, de manera que una falla del servidor principal no afecte también a las copias de seguridad.
También se debería restringir el acceso a los respaldos únicamente al personal autorizado.

¿Cómo identificaría cada archivo?

Utilizaría un nombre que permita reconocer fácilmente el sistema, la fecha y la hora en que se realizó el respaldo.

Por ejemplo: tecnostore_backup_2026-08-17_020000.sql

De esta manera, se puede identificar que corresponde a un respaldo de TecnoStore, realizado el 17 de agosto de 2026 a las 02:00 horas.

¿Por qué es importante probar periódicamente la restauración?

Es importante porque tener un archivo de respaldo no garantiza que pueda utilizarse correctamente.
Se deben realizar pruebas periódicas de restauración para comprobar que los respaldos estén completos y puedan utilizarse para recuperar la información en caso de una falla.
Estas pruebas deberían realizarse en un ambiente separado de producción para no afectar la base de datos que está funcionando.

# Parte 3: Registro de cambios 
### Bitácora de cambios

| Fecha y hora     | Responsable       | Cambio realizado                                                   | Script/comando utilizado                                | Motivo del cambio                                                       |
| ---------------- | ----------------- | ------------------------------------------------------------------ | ------------------------------------------------------- | ----------------------------------------------------------------------- |
| 2026-08-17 10:30 | Administrador DBA | Creación de usuario para equipo de ventas con permisos de consulta | `CREATE USER ventas_consulta IDENTIFIED BY "********";` | Permitir al equipo de ventas consultar información de la base de datos. |.



# Parte 4: Situación final 

¿Autorizaría el procedimiento?

  No autorizaría el procedimiento de esa manera.
  Aunque el cambio sea pequeño, se trata de una modificación sobre una tabla de producción. Por lo tanto, debe existir un procedimiento previo que permita controlar el cambio y mantener la trazabilidad.

¿Qué debería realizar antes del cambio?

  -Antes de realizar la modificación, el desarrollador debería:

  -Realizar un respaldo antes de modificar la tabla.

  -Verificar y revisar el cambio que se realizará.

  -Registrar el cambio en la bitácora.

  -Dejar registrado el script o comando que será utilizado.

  -Contar con la autorización correspondiente antes de modificar producción.


¿Qué debería registrar después?

  Después de realizar el cambio, se debería registrar:

  1.Fecha y hora.

  2.Responsable del cambio.

  3.Cambio realizado.

  4.Script o comando utilizado.

  5.Motivo del cambio.

  6.Resultado de la modificación.



Justificación

  No se debería realizar el cambio sin respaldo ni registro. El hecho de que sea un cambio pequeño no elimina el riesgo de afectar la información de producción.
  El respaldo permite contar con una forma de recuperar la información en caso de que ocurra un problema, mientras que la bitácora permite mantener la trazabilidad y saber qué se modificó, quién lo hizo, cuándo se realizó   y por qué.
  Por lo tanto, el cambio debe realizarse siguiendo un procedimiento controlado antes de modificar la base de datos de producción. Esto responde directamente a las cuatro preguntas planteadas en la actividad.
