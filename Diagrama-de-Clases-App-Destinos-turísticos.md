La estructura del diagrama se divide en tres partes principales: los agregados, que son las unidades de negocio como Usuario, DestinoTuristico y Notificacion; los repositorios, que se encargan de la persistencia de datos (ej: UsuarioRepository); y los servicios, que contienen la lógica de negocio y actúan como intermediarios entre el frontend y el dominio (ej:ServicioListaFavoritos). La relación entre agregados se gestiona a través de la clase DestinoFavorito para evitar dependencias directas. 
<img width="2246" height="1374" alt="DiagramaProyecto-V3" src="https://github.com/user-attachments/assets/de3d9f24-417f-474a-ab7f-27de5b4bd842"/>


