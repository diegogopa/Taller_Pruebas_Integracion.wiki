
Autor: Diego Alejandro Gómez Papagayo


1. ¿Qué capas fueron más difíciles de probar y por qué?

El contract testing con Pact fue la técnica más difícil de implementar y entender. A diferencia de H2 o los mocks con Mockito, donde el flujo es directo (arrange-act-assert contra un colaborador real o simulado), Pact introduce un modelo mental distinto: el consumidor no prueba al proveedor directamente, sino que declara un contrato que genera un archivo (target/pacts/*.json), y es el proveedor quien lo lee y lo verifica en su propio pipeline. Entender que los dos servicios nunca se levantan al mismo tiempo, y que el @State es responsabilidad del proveedor (no del consumidor) aunque el consumidor sea quien lo nombra, tomó más tiempo asimilar que el resto de técnicas del taller. También costó ver, al principio, la diferencia real entre lo que cubre RegistryControllerIT (sistema, caja negra) y lo que cubre Pact: ambas usan HTTP, pero una valida al proveedor contra sí mismo y la otra valida contra lo que el consumidor espera.


2. ¿Qué beneficios observas en usar mocks frente a H2 o base real?

El beneficio más claro fue la velocidad: las 10 pruebas de RegistryWithMockTest corren en milisegundos porque no abren ninguna conexión ni tocan disco, mientras que las pruebas equivalentes contra H2 (RegistryIT) ya toman décimas de segundo, y las de Testcontainers contra PostgreSQL real toman segundos (arrancar el contenedor solo, en mi máquina, tomó cerca de 1.8 segundos). Esa diferencia se nota especialmente en el ciclo de desarrollo: los mocks son los que uno quiere ejecutar constantemente mientras escribe código, y las pruebas con infraestructura real quedan para antes de integrar. Además, con mocks pude reproducir escenarios que sería casi imposible forzar con una base de datos real, como el SQLException en shouldWrapPersistenceFailure().


3. ¿Cómo mejorarías el diseño de RegistryController o RegistryRepository para facilitar las pruebas automáticas?

Agregaría Bean Validation (@Valid) en PersonDTO, algo que el taller deja como reto adicional y que actualmente no está implementado. Hoy, RegistryController recibe el DTO sin ninguna anotación de validación (@NotBlank, @Min, @Max, etc.), así que toda la responsabilidad de rechazar datos mal formados recae en la lógica de negocio dentro de Registry.registerVoter() o en el manejo de IllegalArgumentException de RegistryExceptionHandler. Si el DTO tuviera sus propias restricciones, Spring devolvería un 400 automáticamente antes de que la petición llegue al caso de uso, lo que separaría con más claridad "esto es un dato mal formado" (validación de entrada, responsabilidad del controlador) de "esto es una regla de negocio" (responsabilidad de Registry). Esto también simplificaría las pruebas de sistema: en vez de depender de que Gender.valueOf() lance una excepción no controlada para probar el 400, se podría probar la validación del DTO de forma más directa y explícita.


4. ¿Qué aprendiste sobre integración continua (CI) al ejecutar tus pruebas con Maven y JaCoCo?

Lo más importante que aprendí es que mvn test y mvn verify sirven propósitos completamente distintos, y confundirlos es peligroso: mvn test solo ejecuta los *Test.java vía Surefire y da BUILD SUCCESS sin haber tocado ninguna prueba de integración, sistema o contrato. Si alguien usara solo mvn test para validar su trabajo, tendría una falsa sensación de seguridad. Solo mvn verify ejecuta también los *IT.java vía Failsafe, incluyendo H2, PostgreSQL con Testcontainers, HTTP y Pact.

También aprendí que la cobertura de JaCoCo no se suma automáticamente entre los dos ciclos: hace falta la fase de merge (combinar jacoco.exec y jacoco-it.exec en jacoco-merged.exec) y una ejecución de report que apunte a ese archivo combinado. Sin ese paso, la cobertura de las pruebas de integración simplemente no contaría, y llegar al 80% global exigido sería, en la práctica, imposible solo con pruebas unitarias.

Por último, ver en la práctica que Docker no siempre está disponible (me pasó en una corrida real: RegistryRepositoryPostgresIT se saltó con Skipped: 5 en vez de fallar) reforzó por qué el taller insiste en usar @EnabledIf en vez de dejar que la prueba falle: en un pipeline de CI real, un compañero sin Docker configurado no debería ver el build en rojo por una dependencia de infraestructura que no le corresponde resolver ahí mismo.
<img width="1916" height="1022" alt="image" src="https://github.com/user-attachments/assets/cacb75b6-b734-45cc-ae21-a07bf9d4b5ec" />
<img width="1915" height="1078" alt="image" src="https://github.com/user-attachments/assets/cbbd32aa-02b5-45d0-88da-a3c1691df399" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/6799ea33-4ceb-4c06-bf91-08bec25ab17f" />
