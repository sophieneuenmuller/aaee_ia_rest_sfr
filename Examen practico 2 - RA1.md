### Directorios inicales
```bash
# Crear directorios
cd ~/Escritorio
mkdir examen_aaee_ra1
cd examen_aaee_ra1
mkdir preg1_frases_sfr preg2_ia_sfr
```

### Ejercicio

```bash
# Directorios
cd preg2_ia_sfr
git clone https://gitealapaloma.decieloytierra.es/isidoro.nevares/aadd_ia_rest
cd aadd_ia_rest

# Agregar README.md
echo "Proyecto Java (Maven) que implementa un cliente REST para consumir una API de Inteligencia Artificial mediante peticiones HTTP.
Permite enviar un prompt en formato JSON a un modelo de IA y procesar la respuesta recibida desde el servicio remoto.
Su objetivo es practicar el uso de `HttpClient`, el consumo de APIs REST y la integración de servicios externos en aplicaciones Java.

Examen 12/02/2026 realizado por Sophie Fajardo Rodriguez" > README.md

# Configurar .gitignore
echo ".project
.settings
.classpath" > .gitignore

# Quitar repo remoto y agregar nuevo repo propio
git remote remove origin
git remote add origin git@github.com:sophieneuenmuller/aaee_ia_rest_sfr.git

# Agregar nuevos archivos y hacer push
git add .
git commit -m "Add README and .gitignore"
git push origin main
```

> [!NOTE] Repositorio remoto
> https://github.com/sophieneuenmuller/aaee_ia_rest_sfr

> [!WARNING] Fichero extra!
> Debido a no haber terminado el examen a tiempo, pero aun así querer terminar lo que indica el ejercicio, se ha agregado este documento al repositorio para una posterior consulta. Debido a que no se ha agregado la dirección de este repositorio, entiendo que no cuenta para el examen y si lo ve el profesor es porque ha curioseado. La hora de finalización de este documento es aproximadamente a las 17:33, 16/02/2026

