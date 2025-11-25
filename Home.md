# 🧩 Sistema de Gestión de Talleres y Seminarios  
Plataforma integral para inscripción, pagos en línea, gestión académica y emisión de certificados.

---

## 📌 1. Descripción General

El **Sistema de Gestión de Talleres y Seminarios** es una plataforma web diseñada para instituciones educativas que buscan optimizar la administración de eventos académicos.  
Permite que los usuarios se inscriban fácilmente, realicen pagos en línea, accedan a materiales previos y descarguen certificados tras la finalización del evento.

Los administradores cuentan con un panel completo para gestionar cupos, ponentes, materiales y el flujo académico de cada taller o seminario.

---

## 🎯 2. Objetivos del Sistema

- Facilitar el acceso de estudiantes y participantes a la oferta académica.  
- Automatizar procesos como inscripción, pago y certificación.  
- Proveer un panel administrativo intuitivo para gestionar eventos, ponentes y materiales.  
- Garantizar una trazabilidad completa del proceso académico.

---

## 👥 3. Tipos de Usuarios

### 🔹 Estudiante / Participante
- Se registra e inicia sesión.  
- Visualiza los talleres y seminarios disponibles.  
- Se inscribe y paga en línea.  
- Accede a materiales previos y posteriores.  
- Descarga certificados.

### 🔹 Ponente
- Accede a su perfil.  
- Carga materiales, documentos o recursos.  
- Monitorea inscritos y asistencia.

### 🔹 Administrador
- Crea y gestiona talleres y seminarios.  
- Define cupos, fechas y ponentes.  
- Administra pagos, certificados y usuarios.  
- Gestiona roles y permisos.

---

## 🏗️ 4. Arquitectura del Proyecto

El sistema está diseñado bajo una arquitectura moderna y escalable:

- **Backend:** Spring Boot + MongoDB Atlas  
- **Frontend:** React con Vite  
- **Autenticación:** JWT  
- **Pasarela de pago:** APIs externas (ej. PayU / MercadoPago)  
- **Despliegue recomendado:** Railway / Render / Vercel

---

## 📦 5. Funcionalidades Principales

### 🧑‍🎓 Para Usuarios
- Registro e inicio de sesión.  
- Vista de eventos disponibles (talleres y seminarios).  
- Inscripción directa con validación de cupos.  
- Pagos en línea.  
- Sección “Mis eventos”.  
- Descarga de certificados en PDF.  
- Descarga de materiales.

### Para ponentes
- Ver usuarios inscritos al taller
- Llenar formulario de asistencia
- Vista de programas en los que es ponente

### 🛠️ Para Administradores
- CRUD de talleres y seminarios.  
- Gestión de cupos.  
- Gestión de ponentes.  
- Carga de materiales.  
- Generación y carga de certificados.  
- Modificación de roles (estudiante, ponente, administrador).  
- Dashboard con métricas básicas.

---

## 📘 6. Flujo General del Usuario

1. El usuario se registra e inicia sesión.  
2. Navega por los talleres/seminarios disponibles.  
3. Selecciona un evento y realiza el pago.  
4. El sistema valida el cupo y confirma la inscripción.  
5. Recibe acceso a los materiales previos.  
6. Después del evento, descarga su certificado.

---
