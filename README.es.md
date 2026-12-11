[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextSearch

> Este repositorio es privado y parte de la especificación de Framework. La implementación, la publicación y la preparación operativa se revisan por separado. Se conservan el material original y su historial.
>
> [Especificación](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextSearch/README.md) · [Planificación y análisis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextSearch)

El inglés es la referencia y el idioma predeterminado de la documentación. Los comandos y las rutas no cambian al traducir el texto. [Política de localización](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Repositorios y módulos relacionados

Referencias de diseño: no demuestran una integración operativa.

- [NextSearch](https://github.com/human-centered-computing/nextsearch)
- [Catálogo de Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)
- [NextDocs](https://github.com/human-centered-computing/nextdocs)
- [Especificación](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextDocs/README.md)
- [NextStorage](https://github.com/human-centered-computing/nextstorage)
- [Especificación](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextStorage/README.md)
- [NextData](https://github.com/human-centered-computing/nextdata)
- [Especificación](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole)
- [Especificación](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)

## Propósito

Espacio de NextLife para buscar e indexar información entre módulos, con resultados limitados por los permisos.

## Diseño y criterios de aceptación propuestos

Define las fuentes del índice, su actualización, las comprobaciones de autorización y la búsqueda según el idioma. Excluye contenido restringido de los resultados de quienes carezcan de autorización.

## Arquitectura

La configuración, las interfaces y las integraciones específicas del producto se desarrollan aquí. Los componentes reutilizables de código abierto se versionan de forma independiente y se referencian desde el catálogo central Core, sin copiarlos al módulo. [Catálogo Core](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md).

## Trabajo existente

El repositorio personal de NextLife conserva el espacio de trabajo anterior. Es una referencia para evaluar una eventual migración: aquí no se han copiado su código ni su configuración. Antes de migrarlo, revisa las dependencias, las licencias, la privacidad y la gestión de secretos. [NextSearch](https://github.com/muratdelen/NextLife/tree/main/apps/NextSearch).

**Estado:** Solo hay una base documental; la aplicación anterior no se ha migrado a este repositorio.
