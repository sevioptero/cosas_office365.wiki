Contenido:

* [Implementar Office 365](#implementar-office-365)
* [Canales de actualización](#canales-de-actualización)
* [Licencias](#licencias)
* [Labs](#labs)
* [Enlaces](#enlaces)

***

# Implementar Office 365
* [Implementar Office 365 ProPlus desde un origen local](https://docs.microsoft.com/es-es/deployoffice/deploy-office-365-proplus-from-a-local-source)
* [Implementar Office 365 ProPlus desde la nube](https://docs.microsoft.com/es-es/deployoffice/deploy-office-365-proplus-from-the-cloud)
* [Office Deployment Tool](https://www.microsoft.com/en-us/download/details.aspx?id=49117)
* [Herramienta de personalización de Office](https://config.office.com/)

# Canales de actualización
* Canal mensual (anteriormente Canal actual): 
```
CDNBaseUrl = http://officecdn.microsoft.com/pr/492350f6-3a01-4f97-b9c0-c7c6ddf67d60
```
* Canal semianual (anteriormente Canal diferido:):
```
CDNBaseUrl = http://officecdn.microsoft.com/pr/7ffbc6bf-bc32-4f92-8982-f9dd17fd3114
```
* Canal mensual (dirigido) (anteriormente First Release para Canal actual):
```
CDNBaseUrl = http://officecdn.microsoft.com/pr/64256afe-f5d9-4f86-8936-8840a6a4f5be
```
* Canal semianual (dirigido) (anteriormente Primera versión de Canal diferido):
```
CDNBaseUrl = http://officecdn.microsoft.com/pr/b8f9b850-328d-4355-9145-c59439a0c4cf
```

Fuente: 
* [Cambiar el canal de actualización después de permitir que los clientes de Office 365 reciban actualizaciones de Configuration Manager](https://docs.microsoft.com/es-es/sccm/sum/deploy-use/manage-office-365-proplus-updates#change-the-update-channel-after-you-enable-office-365-clients-to-receive-updates-from-configuration-manager)

## Consultar el canal de actualización
Desde PowerShell podemos consultar el canal de actualización así:
```powershell
Get-ItemPropertyValue -Path "hklm:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration\" -Name "CDNBaseUrl"
```

# Licencias
* [Información general sobre la activación en equipos compartidos de Aplicaciones de Microsoft 365](https://docs.microsoft.com/es-es/deployoffice/overview-shared-computer-activation)
* [Licencias basadas en dispositivos para las aplicaciones de Microsoft 365 para empresas](https://docs.microsoft.com/es-es/deployoffice/device-based-licensing)

# Labs
* [Create free Office 365 test sandbox tenant](https://www.youtube.com/watch?v=h2BwRXxupC8)

# Enlaces
* [Historial de actualizaciones de Office 365 ProPlus (ordenado por fecha)](https://docs.microsoft.com/es-es/officeupdates/update-history-office365-proplus-by-date)
* [Información general de los canales de actualización para Office 365 ProPlus](https://docs.microsoft.com/es-es/deployoffice/overview-of-update-channels-for-office-365-proplus)
* [Historial de actualizaciones de Office para Mac](https://docs.microsoft.com/es-es/officeupdates/update-history-office-for-mac)
* [Why am I not getting the latest updates for Office 365, Outlook 2019 or Outlook 2016?](https://www.msoutlook.info/question/office-update-channels)
* [Switching between Office 365 for Business, Office Insider and Office Insider Fast without re-installing](https://www.msoutlook.info/question/office-365-for-business-office-insider-fast-builds)