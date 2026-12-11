# Clínica NovaMed · TI3062 · Lista 4

Proyecto individual de Roger César Campos Guthrie para Gestión de Seguridad de la Información, INACAP La Serena. SecureProject documenta el laboratorio NovaMed de dos capas, con Apache/PHP en web-4 y MariaDB en bd-4.

- [Sistema de gestión publicado](https://ti3062-4.camposroger450.workers.dev/)
- [Expediente JSON](data/proyecto-4.json)
- [Evidencias técnicas](evidencias-ti3062-4/)
- [Fuentes de precios y capturas de AWS](costos/)

Al abrir el sitio, se carga el expediente publicado en el almacenamiento del navegador. Usa **Importar JSON** con el expediente del repositorio para restaurar sus datos y capturas. **Exportar JSON** incluye las imágenes guardadas y **Descargar PDF** genera el informe desde el expediente activo. La sección **Documentación → Pauta y brechas** contrasta los 24 indicadores de la Evaluación 4.

La topología evidenciada usa 10.0.0.0/16. La pauta para la lista 04 indica 10.4.0.0/16. La publicación actual usa Cloudflare Workers. La pauta indica Cloudflare Pages con dominio pages.dev y un repositorio llamado ti3062-NN. Estas diferencias quedan registradas para la defensa.
