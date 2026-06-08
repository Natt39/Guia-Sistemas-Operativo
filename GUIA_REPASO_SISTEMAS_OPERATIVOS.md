# 📘 Guía de Repaso – Sistemas Operativos
### Redes: Conversiones, Direccionamiento IP y Subnetting

---

## Parte I – Conversiones

> **Pesos de referencia:** `128 | 64 | 32 | 16 | 8 | 4 | 2 | 1`

---

### A. Binario a Decimal
> Sume los pesos correspondientes a cada bit en 1.

| N° | Binario    | Decimal |
|----|------------|---------|
| 1  | 10110100   | 180     |
| 2  | 01100110   | 102     |
| 3  | 11010110   | 214     |
| 4  | 11000011   | 195     |
| 5  | 10000001   | 129     |
| 6  | 00110011   | 51      |
| 7  | 11111100   | 252     |
| 8  | 10101010   | 170     |
| 9  | 11100000   | 224     |

---

### B. Decimal a Binario (8 bits)
> Reste los pesos de izquierda a derecha.

| N° | Decimal | Binario    |
|----|---------|------------|
| 10 | 200     | 11001000   |
| 11 | 192     | 11000000   |
| 12 | 100     | 01100100   |
| 13 | 145     | 10010001   |
| 14 | 240     | 11110000   |
| 15 | 224     | 11100000   |
| 16 | 63      | 00111111   |
| 17 | 128     | 10000000   |
| 18 | 255     | 11111111   |

---

### C. Hexadecimal ↔ Binario
> Cada dígito hexadecimal equivale a 4 bits.

| N° | Entrada  | Resultado  |
|----|----------|------------|
| 19 | A3       | 10100011   |
| 20 | B7       | 10110111   |
| 21 | 3E       | 00111110   |
| 22 | 11001010 | CA         |
| 23 | 11110001 | F1         |
| 24 | 10110101 | B5         |
| 25 | FF       | 11111111   |
| 26 | 01101110 | 6E         |
| 27 | D4       | 11010100   |

---

## Parte II – Clases, Rangos y Direcciones Especiales

> Para cada dirección IP, se indica su clase (A, B, C o D) y si es pública o privada. Si corresponde a una dirección especial, se señala cuál (loopback, APIPA o multicast).

| N° | Dirección IP    | Clase | Tipo                   |
|----|-----------------|-------|------------------------|
| 28 | 10.25.3.7       | A     | Privada                |
| 29 | 172.20.5.1      | B     | Privada                |
| 30 | 192.168.0.100   | C     | Privada                |
| 31 | 8.8.8.8         | A     | Pública                |
| 32 | 200.45.12.9     | C     | Pública                |
| 33 | 127.0.0.1       | —     | Especial – Loopback    |
| 34 | 169.254.10.5    | —     | Especial – APIPA       |
| 35 | 224.0.0.5       | D     | Multicast              |

---

## Parte III – Problemas de Aplicación

---

### Problema 1 – La Oficina Nueva (FLSM)

Una empresa arrienda una oficina y el ISP le asigna la red `192.168.50.0 /24`. Se decide segmentarla en **8 subredes de igual tamaño**.

#### a) Bits destinados a la subred y nueva máscara

- Se destinan **3 bits** a la porción de subred.
- Nueva máscara CIDR: `/27`
- Nueva máscara decimal: `255.255.255.224`

#### b) Hosts útiles por subred

- Cada subred admite **30 hosts útiles** *(se restan 2: dirección de red y broadcast)*.

#### c) Tabla de las tres primeras subredes

> **Salto:** `256 - 224 = 32`

| Sub | Dir. de Red      | 1er Host       | Último Host    | Broadcast       |
|-----|------------------|----------------|----------------|-----------------|
| 1   | 192.168.50.0     | 192.168.50.1   | 192.168.50.30  | 192.168.50.31   |
| 2   | 192.168.50.32    | 192.168.50.33  | 192.168.50.62  | 192.168.50.63   |
| 3   | 192.168.50.64    | 192.168.50.65  | 192.168.50.94  | 192.168.50.95   |

---

### Problema 2 – El Colegio (VLSM)

Red disponible: `10.0.0.0 /24`

| Segmento         | Equipos |
|------------------|---------|
| Laboratorio      | 50 PC   |
| Profesores       | 20 PC   |
| Enlace routers   | 2 equipos |

#### a) Cálculo por segmento

**50 PC → /26**
- 2⁶ = 64 hosts → máscara `255.255.255.192` | Salto: `64`

| Sub | Dir. de Red | 1er Host  | Último Host | Broadcast  |
|-----|-------------|-----------|-------------|------------|
| 1   | 10.0.0.0    | 10.0.0.1  | 10.0.0.62   | 10.0.0.63  |

**20 PC → /27**
- 2⁵ = 32 hosts → máscara `255.255.255.224` | Salto: `32`

| Sub | Dir. de Red | 1er Host  | Último Host | Broadcast  |
|-----|-------------|-----------|-------------|------------|
| 1   | 10.0.0.64   | 10.0.0.65 | 10.0.0.94   | 10.0.0.95  |

**2 Equipos → /30**
- 2² = 4 hosts → máscara `255.255.255.252` | Salto: `4`

| Sub | Dir. de Red | 1er Host  | Último Host | Broadcast  |
|-----|-------------|-----------|-------------|------------|
| 1   | 10.0.0.96   | 10.0.0.97 | 10.0.0.98   | 10.0.0.99  |

#### Tabla Completa

| Subred                  | Dir. de Red | 1er Host  | Último Host | Broadcast  | Máscara Decimal   | Salto |
|-------------------------|-------------|-----------|-------------|------------|-------------------|-------|
| 1 – Laboratorio (50 PC) | 10.0.0.0    | 10.0.0.1  | 10.0.0.62   | 10.0.0.63  | 255.255.255.192   | 64    |
| 2 – Profesores (20 PC)  | 10.0.0.64   | 10.0.0.65 | 10.0.0.94   | 10.0.0.95  | 255.255.255.224   | 32    |
| 3 – Enlace Routers (2)  | 10.0.0.96   | 10.0.0.97 | 10.0.0.98   | 10.0.0.99  | 255.255.255.252   | 4     |

#### b) Direcciones sin asignar

El bloque `/24` tiene **256 direcciones**. La última red termina en `10.0.0.100`, por lo tanto:

> **256 - 100 = 156 direcciones sin asignar** *(desde 10.0.0.100 hasta 10.0.0.255)*

---

### Problema 3 – Diagnóstico de Red

**Equipo configurado:** IP `172.16.5.130` / Máscara `255.255.255.192`

| Ítem                    | Resultado                                         |
|-------------------------|---------------------------------------------------|
| a) Clase                | **Clase B** (Privada)                             |
| b) Notación CIDR        | **/26**                                           |
| c) Dirección de red     | **172.16.5.128**                                  |
| d) Dirección broadcast  | **172.16.5.191**                                  |
| e) ¿172.16.5.200 es de la misma subred? | **No.** Pertenece a la subred 192, no a la 128. |

**Detalle subred del equipo 200:**

| Dir. de Red   | 1er Host       | Último Host    | Broadcast       | Máscara Decimal   | Salto |
|---------------|----------------|----------------|-----------------|-------------------|-------|
| 172.16.5.192  | 172.16.5.193   | 172.16.5.254   | 172.16.5.255    | 255.255.255.192   | 64    |

---

### Problema 4 – Cámaras de Seguridad (VLSM)

Red base: `192.168.1.0 /24`

| Segmento               | Equipos    |
|------------------------|------------|
| Dispositivos personales | 14 equipos |
| Cámaras                | 5 cámaras  |

**14 Equipos → /28**
- 2⁴ = 16 hosts (14 útiles) → máscara `255.255.255.240` | Salto: `16`

| Sub | Dir. de Red   | 1er Host      | Último Host   | Broadcast      |
|-----|---------------|---------------|---------------|----------------|
| 1   | 192.168.1.0   | 192.168.1.1   | 192.168.1.14  | 192.168.1.15   |

**5 Cámaras → /29**
- 2³ = 8 hosts (6 útiles) → máscara `255.255.255.248` | Salto: `8`

| Sub | Dir. de Red   | 1er Host      | Último Host   | Broadcast      |
|-----|---------------|---------------|---------------|----------------|
| 1   | 192.168.1.16  | 192.168.1.17  | 192.168.1.22  | 192.168.1.23   |

---

## Parte IV – Preguntas de Selección Múltiple

| N° | Pregunta | Respuesta correcta |
|----|----------|--------------------|
| 1  | ¿Qué organización administra las IP públicas a nivel mundial? | **D) IANA** |
| 2  | ¿Cuál fue el objeto original del protocolo TCP/IP? | **B) Interconectar redes con sistemas UNIX** |
| 3  | ¿Cuál de los siguientes protocolos NO pertenece a la capa de Internet/red? | **C) FTP** |
| 4  | ¿Qué clase de IP está reservada para multicast? | **D) Clase D** |
| 5  | ¿Qué técnica de subnetting genera subredes de distinto tamaño? | **C) VLSM** |
| 6  | ¿Cuál es la longitud de una dirección IPv4? | **C) 32 bits** |
| 7  | ¿Cuál es la principal ventaja de VLSM sobre FLSM? | **D) Optimización de recursos** |
| 8  | Los puertos "bien conocidos" corresponden al rango: | **B) 0-1023** |
| 9  | ¿Cuál dirección NO es válida para un host en 192.168.1.0/26? | **C) 192.168.1.64** |
| 10 | ¿Qué máscara corresponde a una subred con al menos 30 hosts? | **C) 255.255.255.224** |
| 11 | ¿Cuál es la dirección de loopback? | **B) 127.0.0.1** |
| 12 | ¿Cuál NO es un rango de direcciones privadas? | **D) 200.100.0.0/16** |
| 13 | Un equipo muestra 169.254.45.10 ¿Qué indica? | **B) No recibió dirección del servidor DHCP (APIPA)** |
| 14 | ¿Cuántas subredes /28 caben dentro de una red /24? | **C) 16** |

---

## 🏆 Reto Final Integrador – La Sucursal

**Empresa:** Comercial del Pacífico – Sucursal Valparaíso  
**Bloque asignado:** `172.16.8.0 /24`  
**Técnica:** VLSM

### Inventario de equipos

| Departamento      | Hosts requeridos |
|-------------------|-----------------|
| Administración    | 60 hosts        |
| Ventas            | 28 hosts        |
| Soporte           | 10 hosts        |
| Enlace WAN        | 2 equipos       |

---

### a) Clase de la red

> La red `172.16.8.0` corresponde a **Clase B – Privada**

---

### b) Aplicación de VLSM (de mayor a menor)

**60 Hosts – Administración → /26**
- 2⁶ = 64 hosts → máscara `255.255.255.192` | Salto: `64`

| Sub | Dir. de Red  | 1er Host     | Último Host  | Broadcast     |
|-----|--------------|--------------|--------------|---------------|
| 1   | 172.16.8.0   | 172.16.8.1   | 172.16.8.62  | 172.16.8.63   |

**28 Hosts – Ventas → /27**
- 2⁵ = 32 hosts → máscara `255.255.255.224` | Salto: `32`

| Sub | Dir. de Red  | 1er Host     | Último Host  | Broadcast     |
|-----|--------------|--------------|--------------|---------------|
| 2   | 172.16.8.64  | 172.16.8.65  | 172.16.8.94  | 172.16.8.95   |

**10 Hosts – Soporte → /28**
- 2⁴ = 16 hosts → máscara `255.255.255.240` | Salto: `16`

| Sub | Dir. de Red  | 1er Host     | Último Host  | Broadcast      |
|-----|--------------|--------------|--------------|----------------|
| 3   | 172.16.8.96  | 172.16.8.97  | 172.16.8.110 | 172.16.8.111   |

**2 Equipos – Enlace WAN → /30**
- 2² = 4 hosts → máscara `255.255.255.252` | Salto: `4`

| Sub | Dir. de Red   | 1er Host      | Último Host   | Broadcast      |
|-----|---------------|---------------|---------------|----------------|
| 4   | 172.16.8.112  | 172.16.8.113  | 172.16.8.114  | 172.16.8.115   |

#### Tabla Final Consolidada

| Sub | Departamento        | Dir. de Red   | 1er Host      | Último Host   | Broadcast      | Máscara Decimal   | CIDR |
|-----|---------------------|---------------|---------------|---------------|----------------|-------------------|------|
| 1   | Administración (60) | 172.16.8.0    | 172.16.8.1    | 172.16.8.62   | 172.16.8.63    | 255.255.255.192   | /26  |
| 2   | Ventas (28)         | 172.16.8.64   | 172.16.8.65   | 172.16.8.94   | 172.16.8.95    | 255.255.255.224   | /27  |
| 3   | Soporte (10)        | 172.16.8.96   | 172.16.8.97   | 172.16.8.110  | 172.16.8.111   | 255.255.255.240   | /28  |
| 4   | Enlace WAN (2)      | 172.16.8.112  | 172.16.8.113  | 172.16.8.114  | 172.16.8.115   | 255.255.255.252   | /30  |

---

### c) Direcciones sin asignar

El bloque `/24` tiene **256 direcciones**. La última red termina en `172.16.8.116`, por lo tanto:

> **256 - 116 = 140 direcciones sin asignar** *(desde 172.16.8.116 hasta 172.16.8.255)*

---

*Guía preparada para repaso de la asignatura Sistemas Operativos*
