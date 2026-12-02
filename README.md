# AvisaQR

Aplicación web para avisar de averías en comunidades de propietarios mediante códigos QR. Proyecto final del ciclo de Desarrollo de Aplicaciones Web (IES Chan do Monte, 2026).

El despacho que administra las comunidades crea las zonas de cada edificio (portal, ascensor, garaje...) e imprime un QR para cada una. El vecino escanea el QR con el móvil, escribe el PIN de la comunidad y avisa de la avería. Antes de enviarla ve las averías que ya están abiertas en esa zona y, si es la misma, pulsa "Me afecta".

## Funciones

**Panel del administrador**

- Comunidades, zonas y PIN de cada comunidad.
- Hoja de QR para imprimir, de una zona o de toda la comunidad.
- Listado de averías con estado y prioridad.
- Botón "Solicitar reparación", que abre WhatsApp con la avería ya redactada.
- Avisos para el tablón de la comunidad.
- Informe de cada comunidad: averías abiertas y resueltas, tiempo medio de reparación y averías por zona.

**Parte de los vecinos** (sin registro, con el PIN)

- Página del QR con las averías abiertas de la zona y el formulario, con foto opcional.
- Página de la comunidad con los avisos, las averías abiertas y el formulario para cualquier zona.
- Historial, consulta por código y botón "Sigue sin funcionar" en las averías resueltas.

## Tecnologías

- PHP 8.5 y Symfony 7.4
- MySQL 8.4 con Doctrine
- Twig y Bootstrap 5 (AssetMapper)
- endroid/qr-code-bundle para los QR
- symfony/rate-limiter para limitar intentos de PIN y envíos

## Requisitos

- PHP 8.2 o superior con las extensiones `gd`, `intl`, `pdo_mysql`, `fileinfo` y `mbstring`
- MySQL 8
- Composer
- Symfony CLI

## Instalación

1. Clonar el repositorio e instalar las dependencias:

```bash
git clone https://github.com/USUARIO/avisaqr.git
cd avisaqr
composer install
php bin/console importmap:install
```

2. Crear el archivo `.env.local` con los datos de la base de datos:

```
DATABASE_URL="mysql://root:@127.0.0.1:3306/avisaqr?serverVersion=8.4.3&charset=utf8mb4"
```

3. Crear la base de datos y las tablas:

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

4. Crear el primer administrador. No hay registro público, así que se genera el hash de la contraseña:

```bash
php bin/console security:hash-password
```

y se inserta en MySQL con ese hash:

```sql
INSERT INTO administrador (email, roles, password, nombre)
VALUES ('admin@avisaqr.es', '["ROLE_ADMIN"]', 'HASH_GENERADO', 'Nombre del despacho');
```

5. Arrancar el servidor:

```bash
symfony server:start
```

El panel está en `http://127.0.0.1:8000/panel`.

## Probar desde el móvil

Para escanear los QR con un móvil hace falta una dirección pública. Con el servidor arrancado, en otra consola:

```bash
cloudflared tunnel --url http://127.0.0.1:8000
```

Hay que entrar en el panel desde la dirección que da el túnel y generar la hoja de QR desde ahí. Los QR se crean con la dirección de la página abierta, así que si se generan desde `localhost` el móvil no podrá abrirlos.

## Autor

Hugo Sepúlveda Aguete