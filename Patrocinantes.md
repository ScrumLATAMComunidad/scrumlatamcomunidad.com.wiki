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

- **Patrocinante**

### Atributos:

- **+tipo**: str

- **+nombre**: str

- **+logotipo**: file

- **+descripcion**: str

- **+url**: str

- **#email**: str

- **#telefono**: int

### Comportamientos:

Por los momentos no posee comportamientos personalizados

![clase_Patrocinante](https://github.com/ScrumLATAMComunidad/scrumlatamcomunidad.com/assets/132786011/df3b4213-df23-4765-a34a-1819d6548303)