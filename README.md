# CEIA - Aprendizaje Profundo

Repositorio privado para el curso de Aprendizaje Profundo de la Carrera de Especialización en Inteligencia Artificial (CEIA) - FIUBA.

## Configuración

### Variables de usuario (locales)
Este repositorio utiliza variables de git configuradas **localmente** (no globales) para mantener separadas las credenciales de trabajo:

```bash
git config --local user.name "ElianaHarriet"
git config --local user.email "eharriet@fi.uba.ar"
```

Estas variables solo aplican a este repositorio y no afectan la configuración global de tu sistema.

### Submódulo
El repositorio incluye un submódulo con el contenido del curso:

```
aprendizaje_profundo/  (rama: ap_2026)
└─ https://github.com/FIUBA-Posgrado-Inteligencia-Artificial/aprendizaje_profundo
```

Para inicializar y descargar el submódulo después de clonar el repositorio:

```bash
git submodule update --init --recursive
```

### Entorno virtual (uv)
El proyecto usa [uv](https://github.com/astral-sh/uv) para gestionar el entorno virtual y las dependencias.

```bash
uv venv .venv --python 3.11
uv pip install -r requirements.txt
```

## Estructura

```
CEIA-aprendizaje_profundo/
├── aprendizaje_profundo/    # Submódulo con materiales del curso (rama ap_2026)
├── TP1/                     # Trabajos prácticos
├── requirements.txt         # Dependencias del proyecto
└── README.md                # Este archivo
```

## Primeros pasos

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/ElianaHarriet/CEIA-aprendizaje_profundo.git
   cd CEIA-aprendizaje_profundo
   ```

2. **Inicializar el submódulo:**
   ```bash
   git submodule update --init --recursive
   ```

3. **Crear entorno virtual e instalar dependencias:**
   ```bash
   uv venv .venv --python 3.11
   uv pip install -r requirements.txt
   ```

4. **Verificar la configuración local:**
   ```bash
   git config --local -l | grep user
   ```

## Uso

- Todos los cambios se comitean contra la rama `main` de este repositorio
- El submódulo `aprendizaje_profundo` está fijado en la rama `ap_2026`
- Para actualizar el submódulo: `git submodule update --remote`

---

*Configurado el 2026-05-08*
