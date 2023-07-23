Acá se llevara información sobre los requerimientos para el registro de patrocinantes de la comunidad.

## Estructura de Datos

### Patrocinante

- **Tipo de Patrocinante** (Empresa o Persona), Tipo selección simple, tipo texto, obligatorio.

- **Nombre**, tipo texto, obligatorio.

- **Logotipo o Foto**, Tipo imagen (jpg o png), tamaño máximo de 220x220 pixeles, obligatorio.

- **Descripción**, tipo texto, obligatorio.

- **Enlace Web**, Tipo texto, opcional.

- **Correo electrónico**, Tipo texto, obligatorio.

- **Teléfono de contacto**, Tipo numérico, opcional.

## Diagrama de Clase

### Clase:

- **![CommunitySponsor](https://github.com/ScrumLATAMComunidad/scrumlatamcomunidad.com/assets/132786011/104a4620-d09b-4ef4-84f3-fa19d1bdbc1b)**

### Atributos:

- **+name**: str

- **+information**: str

- **+logo_photo**: file

- **+type**: str

- **+website**: str

- **#email**: str

- **#phone**: int

### Comportamientos:

Por los momentos no posee comportamientos personalizados

![CommunitySponsor](https://github.com/ScrumLATAMComunidad/scrumlatamcomunidad.com/assets/132786011/08eff710-d7c0-439a-bda2-cd2621715a3b)