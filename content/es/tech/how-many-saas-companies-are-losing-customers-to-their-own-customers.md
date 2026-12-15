---
title: '¿A cuántas empresas SaaS les están quitando clientes los equipos de ingeniería de sus propios clientes?'
date: '2026-12-15'
description: Las herramientas de IA permiten a las empresas reconstruir en un fin de semana partes del software que pagan. ¿Por qué seguirían dispuestos a pagarte tus clientes?
tags: ['ai', 'saas', 'software-engineering']
published: true
---

En su [análisis del crecimiento del SaaS en 2026](https://mackgrenfell.com/writing/saas-growth-2026), Mack Grenfell destaca un cambio llamativo en los datos de suscripciones de Stripe. En septiembre, **42 de 48** grupos de negocios de suscripción estaban creciendo. A mediados de diciembre, **39 estaban decreciendo**.

Gran parte de ese descenso parece venir de clientes existentes que gastan menos o cancelan sus suscripciones. Una de las hipótesis que explora Mack es que las empresas están haciendo hueco en sus presupuestos para herramientas de IA.

Sin embargo, me pregunto si hay otra dinámica en juego. ¿Qué pasa cuando esas mismas herramientas de IA permiten a las empresas **reemplazar parte del software que están pagando**?

Este trimestre estamos revisando algunas de las herramientas SaaS que paga nuestro equipo. A medida que cada suscripción llega a su renovación, nos hacemos una pregunta que hace un año probablemente no nos habríamos molestado en plantear.

> ¿El valor que obtenemos justifica otro año de suscripción si nuestros propios ingenieros podrían construir las partes que usamos en un fin de semana productivo?

Postman es un ejemplo. Pagábamos una suscripción anual para un equipo de diez personas, principalmente para compartir una biblioteca de peticiones a APIs y alojar la documentación de nuestra API.

Postman tiene una cantidad considerable de funcionalidad que probablemente nos llevaría mucho tiempo reproducir. Pero ¿cuánta de esa funcionalidad usamos realmente?

En nuestro caso, una pequeña aplicación interna para compartir peticiones y un sitio web estático para la documentación de nuestra API cumplirían su función.

Hace un año me habría costado justificar destinar recursos de ingeniería a construir cualquiera de esas dos herramientas. Hoy, con una especificación bien escrita y un agente de IA, me costaría justificar por qué no hemos explorado al menos la posibilidad.

Lo que me parece interesante es la rapidez con la que está cambiando la economía de esta decisión. El coste de renovar una suscripción es relativamente predecible, mientras que el coste inicial de construir una alternativa no deja de bajar.

Para algunas aplicaciones, **esas dos curvas quizá ya se hayan cruzado**.

Y cuando lo que podemos construir cambia tanto en un año, ¿por qué nos comprometeríamos a pagar el precio por usuario de hoy durante los próximos tres?

Creo que 2027 será el último año en que muchas empresas den por sentados los precios por usuario y los contratos SaaS plurianuales.

Por supuesto, hay una trampa.

Si reemplazamos 30 suscripciones SaaS por 30 aplicaciones desarrolladas internamente, enhorabuena, ahora tenemos **30 aplicaciones adicionales** que mantener, asegurar, desplegar y soportar en el futuro previsible.

También hay una diferencia considerable entre reemplazar una herramienta accesoria y reemplazar software profundamente integrado en nuestras operaciones. El coste de migrar datos, volver a formar a todo el equipo, reconstruir integraciones y cambiar flujos de trabajo establecidos puede superar fácilmente a años de cuotas de suscripción.

Pero cada vez más, al evaluar si construir algo nosotros mismos, encuentro que uno de los recursos más caros que necesitamos es el tiempo y la atención de alguien que entienda a fondo el proceso y pueda describir exactamente lo que la herramienta necesita hacer.

Alguien que pueda traducir ese conocimiento en una especificación o un plan que una IA pueda implementar.

A partir de ahí, las cosas se están volviendo sorprendentemente fáciles.

Ahora bien, nosotros también vendemos SaaS. Y sería bastante ingenuo pensar que nuestros clientes no están teniendo exactamente la misma conversación sobre nosotros.

Si entender el flujo de trabajo es la parte más difícil cuando construimos para nosotros mismos, también puede ser **lo más valioso que hacemos por nuestros clientes**.

Como empresas SaaS, pasamos años acumulando conocimiento sobre una industria, sus procesos, sus excepciones y sus problemas recurrentes. Cada implementación nos expone a distintas formas de resolver problemas similares, a distintas restricciones operativas y, de vez en cuando, a formas muy creativas de romper nuestro software.

Creo que tendemos a subestimar lo valioso que es ese conocimiento acumulado.

Por ejemplo, si un cliente nos pide un dashboard para seguir las entregas retrasadas, probablemente podríamos construir uno con relativa rapidez. Ellos también.

Pero ¿qué haría realmente el despachador con esa información?

Cuando una entrega aparece como retrasada, puede que ya sea demasiado tarde para intervenir. Quizá lo que el despachador necesita es una señal más temprana de que una ruta se está quedando atrás.

¿Cuánto más temprana? ¿En qué momento un retraso se vuelve irreversible? ¿Hay otro conductor cerca con capacidad suficiente para hacerse cargo de la entrega? ¿Reasignarla comprometería otras tres entregas? ¿Cuántos falsos positivos podemos permitirnos antes de que el despachador empiece a ignorar nuestras alertas por completo?

Estas son el tipo de preguntas que te enseñan a hacer años de trabajo con decenas de clientes que se enfrentan a problemas operativos similares.

Y por eso creo que tenemos que apostar mucho más por la **parte de servicio del SaaS**, especialmente el trabajo consultivo de entender los negocios de nuestros clientes y ayudarles a tomar mejores decisiones operativas.

El esfuerzo de ingeniería detrás de una funcionalidad que nos llevó seis meses construir hace tres años podría ser reproducible hoy en cuestión de días.

El conocimiento acumulado que nos llevó a construir esa funcionalidad concreta de esa manera concreta es considerablemente más difícil de reproducir en un fin de semana productivo.

> Si tus clientes tuvieran acceso a las mismas herramientas de IA que tu equipo de ingeniería, ¿por qué seguirían dispuestos a pagarte?
