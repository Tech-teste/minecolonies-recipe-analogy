# MineColonies Recipe Analogy — Receitas Dinâmicas

[English](#english) · [Português (Brasil)](#português-brasil) · [GitHub beta](https://github.com/Tech-teste/minecolonies-recipe-analogy/releases/tag/v0.8.0-beta.1) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/minecolonies-recipe-analogy-receitas-dinamicas)

## English

An unofficial NeoForge port of [Learn by Analogy](https://github.com/speroperz/learn-by-analogy). Teach MineColonies crafters recipes that can use compatible ingredients from colony stock. In the sawmill preview below, the planks rotate while the result stays at **four sticks**.

![Dynamic recipe preview showing alternating plank variants](ingredient-cycle-en.gif)

Choose **Dynamic: Yes** when teaching a recipe to allow compatible alternatives, or **Dynamic: No** for conventional teaching. To teach from an active colony order, open **Craftable requests**, select the request and check the updated recipe list.

![Three in-game steps for Craftable requests](https://media.forgecdn.net/attachments/2333/631/craftable-requests-en-gif.gif)

**Requirements:** Minecraft Java 1.21.1, Java 21, NeoForge 21.1.x, MineColonies 1.1.1420 and BlockUI 1.0.209. Use the same addon JAR on the client and server. JEI is optional. This beta covers compatible crafting-table recipes. [Profession test matrix](matriz-profissoes-beta.1.csv).

---

## Português (Brasil)

Port independente do Learn by Analogy para ensinar receitas aos fabricantes do MineColonies. Na prévia da serraria, os tipos de tábua alternam e a saída continua sendo **quatro gravetos**.

![Prévia ampliada com tábuas alternando e a saída de gravetos](ingredient-cycle-pt-br.gif)

Use **Dinâmica: Sim** para permitir alternativas compatíveis ou **Dinâmica: Não** para o ensino convencional. Para aproveitar um pedido da colônia, abra **Pedidos fabricáveis**, selecione o pedido e confira a receita na lista atualizada.

![Três etapas de Pedidos fabricáveis em português](https://media.forgecdn.net/attachments/2333/615/craftable-requests-pt-br-gif.gif)

**Requisitos:** Minecraft Java 1.21.1, Java 21, NeoForge 21.1.x, MineColonies 1.1.1420 e BlockUI 1.0.209. Use o mesmo JAR no cliente e no servidor. JEI é opcional. A Beta cobre receitas compatíveis de bancada. [Relatório de validação](VALIDACAO-RECEITAS.md).

## Source and credits / Código e créditos

[Complete beta.1 source archive / Pacote de código-fonte](learnbyanalogy-source-0.8.0-beta.1.zip). Use Java 21 and Gradle 9. Set MINECOLONIES_MODS_DIR to the compile dependencies listed in build.gradle, then run gradle build.

Original Learn by Analogy by **speroperz**. NeoForge port and PT-BR interface by **Mestre e colaboradores**. [MIT license](LICENSE).
