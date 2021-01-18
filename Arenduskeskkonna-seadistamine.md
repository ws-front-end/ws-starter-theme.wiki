**Lokaalse arenduskeskkona seadistamine**. Detailidesse laskumata:

1. Lokaalne server – soovitatav Laragon ([link](https://laragon.org/)); aga võib kasutada ka muud endale sobivat lahendust.
2. Kasutusel on Git, et faile lokaalse- ja dev-serveri vahel sünkroniseerida ja koostööd lihtsustada.
Meie dev-serveris _repository_'de (salvede) loomiseks: [Gitman](http://git.websystems.ee/gitman) ([juhis](http://git.websystems.ee/gitman/gitman.pdf)).
3. Lokaalse Giti seadistuse juhend [Discord](https://discordapp.com/channels/603187809599356947/603187809599356950/702464282524123166)
4. Lokaalse ssh võtme automaatse parooli seadistamise juhend [Stackoverflow](https://stackoverflow.com/questions/18683092/how-to-run-ssh-add-on-windows/#answer-40720527)
5. Lisa ~/user/.ssh/config faili esimeseks reaks: `AddKeysToAgent yes`
5. Ava CMD, ning jooksuta *commandi* `ssh-add "path/to/rsa/file"`
3. Endale meelejärgne IDE, millel peab olema installeeritud [Prettier](https://prettier.io/docs/en/editors.html) ja [ESLint](https://eslint.org/docs/user-guide/integrations) ja [stylelint](https://stylelint.io/).