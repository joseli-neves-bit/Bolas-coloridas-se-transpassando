# Projeto: Movers Art Simulation

Este projeto faz parte do curso de **Simulações Naturais na Khan Academy**.  
Ele simula partículas ("movers") que se deslocam pelo espaço, atraídas por um ponto invisível (o attractor).  
Cada mover deixa uma trilha colorida, criando uma obra de arte dinâmica e generativa.  

## Conceitos aplicados
- **Vetores (`PVector`)** para posição, velocidade e aceleração.  
- **Força de atração gravitacional** calculada entre o attractor e os movers.  
- **Ocultação do attractor** para dar mistério à simulação.  
- **Remoção do background** para permitir que os movers deixem trilhas.  
- **Cores aleatórias** atribuídas a cada mover para criar efeitos artísticos.  

## Código completo

```javascript
var Attractor = function() {
    this.position = new PVector(width/2, height/2);
    this.mass = 20;
    this.G = 1;
};

Attractor.prototype.calculateAttraction = function(m) {
    var force = PVector.sub(this.position, m.position);
    var distance = force.mag();
    distance = constrain(distance, 5, 25);  
    force.normalize();
    var strength = (this.G * this.mass * m.mass) / (distance * distance);
    force.mult(strength);
    return force;
};

// Attractor oculto (não exibido para dar mistério)

var Mover = function(mass, x, y, col) {
    this.position = new PVector(x, y);
    this.velocity = new PVector(1, 0);
    this.acceleration = new PVector(0, 0);
    this.mass = mass;
    this.col = col;   // cor personalizada
};
  
Mover.prototype.applyForce = function(force) {
    var f = PVector.div(force,this.mass);
    this.acceleration.add(f);
};
  
Mover.prototype.update = function() {
    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    this.acceleration.mult(0);
};

Mover.prototype.display = function() {
    noStroke();
    fill(this.col);   // usa a cor definida
    ellipse(this.position.x, this.position.y, this.mass*16, this.mass*16);
};

var movers = [];
var attractor = new Attractor();

for (var i = 0; i < 10; i++) {
    var randomColor = color(random(255), random(255), random(255), 100); 
    movers[i] = new Mover(random(0.1, 2), random(width), random(height), randomColor);
}

draw = function() {
    // background(255, 255, 255); // REMOVIDO para manter trilhas
    // attractor.display();       // REMOVIDO para ocultar o attractor
    
    for (var i = 0; i < movers.length; i++) {
        var force = attractor.calculateAttraction(movers[i]);
        movers[i].applyForce(force);

        movers[i].update();
        movers[i].display();
    }
};
