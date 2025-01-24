#  **RESUMEN DE ACTUALIZACION DEL MÓDULO FISCAL**
![image.png](/.attachments/image-ece72d00-51e1-40ad-ba2f-15814cf9a413.png)
##                  **_PASOS SENCILLOS_**
**1.	Detener el Servicio Fiscal:**

 Abrir Services.msc (Windows + R).
Detener el servicio **`ServicioFiscalPE.`**

**2.	Reemplazar Archivos:**

Copiar los 20 archivos actualizados a **`C:\WolopFiscalPE.`**

Reemplazar WolopFiscalPERegisterTerminal.exe y Wolop.Aloha.dll en **`C:\BootDrv\Aloha\BIN`** de CAJA1 y CAJA2.

![image.png](/.attachments/image-e6727d5e-c992-4f32-998b-7abc336172ed.png)

**3.	Ejecutar Actualizador:**
Ejecutar como administrador WolopFiscalPERegisterTerminal.exe en ambas terminales.

**4.	Iniciar el Servicio Fiscal:**
Iniciar ServicioFiscalPE desde Services.msc.

**5.	Configurar Teclado en CAJA1 y CAJA2:**

Deshabilitar el servicio Panel de escritura a mano y teclado táctil (en inglés: **`Touch Keyboard and Handwriting Panel Service) desde Services.msc.`** 


**6.	Actualizar Cambios Aloha:** 

Actualizar base - vf.bat (QUE ESTA EN LA RUTA **`C:\Wolop\Configuration\ClientPOS`**) **CAJA1**

**7.	Quitar Notificaciones:**

Abrir Configuración (en inglés: Settings) Ir a Personalización > Inicio.
Deshabilitar todas las notificaciones y aplicaciones de inicio.
**_`Reiniciar las terminales.`_**

![image.png](/.attachments/image-2564ce8a-9087-4e9f-959d-29ce1ee416ba.png)


## **Refrescar Aloha – También Reiniciar las CAJAS**

**8.	Verificar:**
- He de confirmar que el servicio ServicioFiscalPE esté activo.
- Realizar pruebas en las terminales el NO funcionamiento del teclado.
- Realizar el cambio de Aloha Manager los cambios


```
1.  Version Aloha 2.03.
1.  check en Asignacion de gaveta
1.  check en tenders
1.  check en Revenue Center
```


![image.png](/.attachments/image-8f5b2fe8-a71f-4323-8dba-74583d6ba50e.png)
