
![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/7551c611-6cab-454f-97f5-df65a4d38b2b) 
# PLATAFORMAS WEB

# PROCESO DE INSTALACION DE MONGODB EN WINDOWS

### 1. Descargar el instalador
Para descargar el instalador procedemos a descargarlo desde la [página oficial](https://www.mongodb.com/try/download/community)


 Seleccionamos la versión de MongoDB Community Server que deseamos instalar. (Tenemos que estar seguros de que versión de windows instalar el msi.)


 ![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/b4d2eb8d-ab42-47e3-b561-6649b07301d5)


### 2. Una vez ya descargado procedemos abrir el archivo .msi

Y seguir con la instalación del setup, por defecto se recomiendo la versión completa al instalar y si no tenemos un servidor como tal y solo queremos levantarlo cuando deseamos, deselecionamos MongoD as a service

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/93eede25-2ece-4854-8639-f0dddcd9ce89)

> Por defecto se instalara en programFiles\MongDB\Server\7.0\data\, ademas de esto activamos MongoDB Compass ya que nos ayuda a previsualizar los datos de mejor manera. Y listo demaremos instalar y esperamos a que complete.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/b17b9c2f-7980-4458-b73f-39438cd513c5)

### 3. Una vez que se haya instalado procedemos a configurar las variables de entorno para que nos permita ejecutar comandos de mongoDB desde cualquier lugar en la línea de comandos. Esto se lo agrega 

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/63db90ca-194a-4f2b-92bb-d6012212718b)

luego nos vamos a Opciones avanzadas y variables de entorno nos dirigimos directamente donde dice Path en variables del sistema le damos editar.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/a0043dfe-67be-44ee-baae-d3fdff4476f3)

y procedemos a editar el path

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/d045a826-606a-45d2-b14b-ea81cadc6675)

le damos en nuevo y ponemos la ruta donde esta mongo, por defecto agregaremos una ruta similar al de la foto.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/21bfbd5e-116d-4279-98c2-96ba71363dab)

Y le damos aceptar y salimos, ya tendríamos los comandos activados.

### 4. Antes de levantarlo debemos crear una carpeta en la raíz del disco local C, esta carpeta llamada "data" y dentro de ella otra carpeta llamada "db" nos ayudara a guardar la configuración de nuestros servidores. 

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/09903d16-ed0a-405e-8cb9-6741f79af0f9)

### 5. Iniciamos MongoDB

Ahora abriremos una terminal y ejecutamos el comando "mongod" para iniciar el servidor MongoDB

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/c4efaec1-596d-4575-bdff-be77fba22ddf)

Presionamos enter y podremos ver que se ha levantado el servidor.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/7827a915-ed4b-4846-8854-978cebde418a)

Ahora verificaremos que todo la version de mongoDB sea la indicada. En otra terminal ponemos el comando "mongos --version"

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/f51ef353-0573-438d-ae7a-6942ceec95c0)

Luego vamos a MongoDB Compass y en nuevo coneccion dejamos por defecto y damos en conectar.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/590afd12-f150-40bd-8a04-73edce79d9e5)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-Maiscal/assets/38108707/313c305e-e137-4008-9f18-042bcc4cf1f3)

Como vemos en la imagen ya estariamos conectados a la base de datos MongoDB por defecto.

### Bibliografia

[https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/)

[https://learn.mongodb.com/](https://learn.mongodb.com/)

