# tools/blender/

Scripts **Python** de automação do Blender para o *BlueBell – Between the Two Worlds* (ver DEC-008 e seção 25.2 do documento central).

Usos previstos:

- exportar vários `.blend` para `.glb` de uma vez, direto em `game/assets/models/`;
- padronizar nomes, escala e orientação dos objetos;
- gerar ou conferir colisões;
- validar assets antes de levá-los para a Godot.

Ainda não há scripts. Eles serão criados quando a exportação manual começar a ficar repetitiva.

Para rodar um script sem abrir a interface do Blender:

```bash
blender --background arquivo.blend --python tools/blender/nome_do_script.py
```
