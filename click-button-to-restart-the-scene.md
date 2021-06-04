```
this.btn = this.add.image(x, y, 'restart');
this.btn.setVisible(false);
this.btn.setInteractive();
this.btn.on('pointerdown', function (pointer) {
    this.scene.restart();
}, this)
```