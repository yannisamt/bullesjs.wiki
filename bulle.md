Script comportement de la bulle :
`  *startAsClone() {
    this.vars.id = this.random(1, 5);
    this.visible = true;
    this.effects.brightness = this.random(1, 10);
    for (let i = 0; i < 30; i++) {
      this.y += 2 + this.toNumber(this.vars.id);
      yield;
    }
    while (!this.touching("edge")) {
      this.y += 1 + this.toNumber(this.vars.id);
      yield;
    }
    this.deleteThisClone();`