- Main: Empezando por la clase principal, nuestra clase Main cuenta con 4 métodos: 
     - Main: El cual es el método predeterminado que hace llamado al método Init para empezar la app.
    -Init: Aquí tenemos el esqueleto principal de nuestra aplicación, es donde dirigimos al usuario a todos los posibles escenarios de la aplicación.
    -Menu: En este método simplemente imprimimos las opciones de nuestro menú principal
    -SubMenuPublicar: Uno de los menús cuenta con un submenú para poder acceder a funciones adicionales, con este método imprimimos ese menú anidado.
-FacebookInstance: Pasamos a lo que vendría siendo nuestra instancia de Facebook, aquí es donde llamamos a todas las librerias de Facebook para poder generar una conexión con su RestApi y poder hacer todas las funciones que nos sean posibles. Esta clase cuenta con 8 variables declaradas globalmente:
    - Facebook (Facebook): Nuestra instancia de facebook4j. 
    - fbClient (fbClient): Nuestra instancia de restFb
    - accessToken: Aquí guardamos la llave que necesitamos para realizar las funciones de Facebook
    -appID: Aqui guardamos el id de nuestra aplicación para poder utilizar sus funciones
    -appSecret: Aquí guardamos la contraseña secreta de la aplicación.
              -pageID: En caso de utilizar una pagina de Facebook con nuestra aplicación , aquí guardamos su ID
              -pageToken: En caso de utilizar una pagina de Facebook, aquí guardamos su token
              -groups: Con ayuda de una lista, guardamos todos los grupos del usuario.
Y los metodos que utilizamos para la clase son:
FacebookInstance(): Constructor de la clase, el cual genera una instancia de Facebook4j con las propiedades que nosotros guardamos.
Properties(): con este método hacemos llamado al archivo de propiedades y extraemos todas las propiedades para utilizarlas en nuestra app.
getFeed(): este método como su nombre lo dice, utiliza la librería de Facebook4j para traer el feed del usuario
getWall(): este método como su nombre lo dice, obtiene el wall del usuario y lo despliega.
getAllGroups(): Obtiene todos los grupos del usuario y los guarda en un listado
getGroup(number): Recibe como parámetro el numero en especifico del grupo que se desea utilizar 

 publish(groupId, message, link): Este método recibe como parámetros el id del grupo, el mensaje y un link , para poder publicarla en el grupo designado
LoggerFacebook: Esta clase su función principal es generar una instancia de Logger para hacer logging y no tener que generar una instancia para cada clase.