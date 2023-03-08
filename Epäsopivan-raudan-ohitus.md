# Windows 11 käyttöjärjestelmän asennus sopimattomaan rautaan

Käynnistä asennusmedia 
paina `shift` ja `f10`
navigoi regedittissä `local machine -> system -> setup`
Luo hakemisto nimellä `LabConfig` (`create new key`)
Luo uudet arvot (`new key dword value`)

| key | name | value |
|-----|------|-------|
| dword | BypassTPMCheck | 1
| dword | BypassRamCheck | 1
| dword | BypassSecureBootCheck | 1

Muutoksien jälkeen palaa asennukseen

