# Persistencia
Crear class Repositorio
De el extenderán las demas clases del tipo repositorioClase:

``public abstract class Repositorio {`

	`private EntityManagerFactory fabrica;`

	`protected EntityManagerFactory obtenerFabrica() {`

		`return fabrica;`
	`}`
	
	`@Inject`
	`void setFabrica(EntityManagerFactory fabrica) {`
		
		`this.fabrica = fabrica;`
	`}`
`}``

Cada clase que extienda de el, tendra la notación _@Service_
