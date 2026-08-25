# Información del Proyecto

## Juego: Area67

## Desarrolladores: Barbaran, Mongelos, Mejia

## Lenguaje: Java (Eclipse)

## Plataforma: PC

## Controles: WASD (Vista top-down)

### 1. Objetivo y Alcance
Objetivo
Sobrevivir en una arena abierta enfrentando hordas de enemigos. El personaje se mueve manualmente y ataca de forma automática. Al derrotar enemigos se obtiene experiencia para subir de nivel y adquirir o mejorar habilidades. Si el personaje muere, la partida finaliza y se reinicia desde cero.

Alcance
Mínimo: Ciclo básico de juego (movimiento, generación de enemigos, ataques automáticos, recolección de experiencia, aumento de nivel, aparición de un jefe y fin de partida al morir).

Máximo: 9 habilidades (activas y pasivas), sistema de mejoras, múltiples tipos de enemigos y jefes, ítems del suelo (salud, escudos, imán de XP), objetos destructibles, resumen de partida y selección de personajes con atributos distintos.

### 2. Sistema de Combate y Habilidades
Los ataques se ejecutan automáticamente según el tiempo de recarga (cooldown) de cada habilidad.

Habilidades Activas
Cuchillos: Lanzamiento con autoapuntado al enemigo más cercano.

Bola de Pinchos: Ataque orbital en círculos alrededor del personaje.

Lanzallamas: Ataque en área (AoE) en cono.

Arma de fuego: Disparo recto alineado con la dirección del movimiento.

La peligrosa: Lluvia de molotovs que explotan al chocar y dejan un área de fuego.

Habilidades Pasivas
Corazón de seda: Incrementa la salud máxima del personaje.

Escudovich: Reduce un porcentaje del daño recibido (Defensa).

Recatate: Aumenta el daño infligido.

Duplicador: Incrementa en +1 los proyectiles de las habilidades activas.

### 3. Personajes
Aneu: Inicia con Arma de fuego. Otorga un boost de +10% de velocidad de movimiento.

DonPollo: Inicia con La peligrosa. Posee Escudovich de forma nativa, pero reduce su velocidad de movimiento.

### 4. Mapa, Enemigos e Ítems
Mapa y Dificultad: Escenario abierto de tipo arena con pocos obstáculos para facilitar el esquive. La dificultad escala en daño y vida de los enemigos a medida que transcurre el tiempo.

Experiencia y Niveles: Los enemigos sueltan tokens de XP (billetes/gemas). Al completar la barra de experiencia, el juego se pausa para permitir la selección o mejora de habilidades.

Ítems del suelo:

Tokens de XP: Necesarios para subir de nivel.

Ítems de vida: Restauran la salud perdida (única forma de curación).

Imán de ítem: Incrementa temporalmente el radio de recolección de objetos.

Ítem de escudo: Concede una reducción de daño temporal.

El Jefe (Boss): Aparece al alcanzar un nivel o ronda determinada, con patrones de ataque propios y marcando el desafío final de la partida.

