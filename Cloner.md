        *whenGreenFlagClicked() {
          this.visible = false;
          while (true) {
            this.createClone();
            this.goto(this.random(-250, 250), -200);
            yield;
          }
        }