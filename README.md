# Entregable final: Seguridad Blockchain y Smart Contracts

Reúne los tres laboratorios autónomos del caso CacaoAndes.

## Integrantes

- Leonardo Andres Carrio Campoverde (leonardo-3003)
- Jose Luis Chanahuano Azogue (JoseLuisCh)
- Denis Fernando Llamuca Melena (Monkyfernando15)

Material original de los laboratorios: Iván Reyes.

## Proyectos

| Semana | Proyecto | Informe | Evidencias |
|---|---|---|---|
| 1 | [Trazabilidad CacaoAndes](semana1-autonomo-cacaoandes/) | [Informe](semana1-autonomo-cacaoandes/docs/INFORME.md) | [Evidencias](semana1-autonomo-cacaoandes/evidencias/) |
| 2 | [Seguridad de red y contratos](semana2-seguridad-blockchain/) | [Informe](semana2-seguridad-blockchain/docs/INFORME.md) | [Evidencias](semana2-seguridad-blockchain/evidencias/) |
| 3 | [Auditoría y protección integral](semana3-auditoria-blockchain/) | [Informe](semana3-auditoria-blockchain/docs/INFORME.md) | [Evidencias](semana3-auditoria-blockchain/evidencias/) |

## Ejecución

Requiere Node.js 24. Cada proyecto es independiente y se ejecuta desde su propia carpeta:

```sh
cd semana2-seguridad-blockchain
npm ci --ignore-scripts    # solo semanas 2 y 3; la semana 1 no tiene dependencias
npm run laboratorio
npm test
```

El historial de commits de cada proyecto original se conserva en este repositorio.
