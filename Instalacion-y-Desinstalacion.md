

````markdown
# 🛠 Instalación de SecurePhish

Sigue estos pasos para instalar y ejecutar **SecurePhish** en tu máquina local.

## 📦 Requisitos previos

- Python 3.8 o superior
- `git`
- Recomendado: entorno virtual (venv o similar)

---

## 🚀 Pasos de instalación

### 1. Clona el repositorio

```bash
git clone https://github.com/someone1a/SecurePhish.git
cd SecurePhish
````

### 2. Crea y activa un entorno virtual

**Linux/macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Instala las dependencias

```bash
pip install -r requirements.txt
```

---

## ▶️ Ejecución de la aplicación

Inicia el servidor Flask con:

```bash
python app.py
```

La aplicación estará disponible en:

```
http://localhost:5000
```

---

## 🧪 Primer uso

Al acceder por primera vez, se te redirigirá a `/setup`, donde deberás definir el usuario y la contraseña de administrador.
Luego podrás iniciar sesión desde `/login` y acceder al panel de control en `/dashboard`.

---

## 🧼 Desinstalación (opcional)

Para eliminar SecurePhish:

```bash
deactivate  # Sal del entorno virtual
cd ..
rm -rf SecurePhish
```

---

## 🧷 Nota de seguridad

> ⚠️ **SecurePhish está destinado únicamente a fines educativos, de concientización y pruebas con consentimiento.**
> Su uso indebido podría violar leyes locales o internacionales. El autor no se responsabiliza por acciones derivadas de un uso no autorizado.

