This package adds a simple dialog based system for managing a bots conversations. This system is based on a dialog stack model and is a trimmed down version of the dialog system found in the v3 version of the Bot Builder SDK. 

- [Getting Started](#getting-started)
- [Reference Docs](https://github.com/Stevenic/botbuilder-toybox/blob/master/docs/botbuilder-toybox-dialogs/README.md)
- [Samples](https://github.com/Stevenic/botbuilder-toybox/tree/master/samples/dialogs)

## Getting Started
To get you started lets walk through converting [v4's echobot sample](https://github.com/Microsoft/botbuilder-js/tree/master/samples/echobot-es6/app.js) to use dialogs. The final version can be found [here](https://github.com/Stevenic/botbuilder-toybox/blob/master/samples/dialogs/echobot-es6/app.js).

First follow the [getting started guide](https://github.com/Microsoft/botbuilder-js/wiki#getting-started) for creating a v4 bot using the Bot Builder SDK. Next add the @preview version of the dialogs package to your project:

```bash
npm install --save botbuilder-toybox-dialogs@preview
```

Next import/require in the [DialogSet](https://github.com/Stevenic/botbuilder-toybox/blob/master/docs/botbuilder-toybox-dialogs/classes/botbuilder_toybox_dialogs.dialogset.md) class and create an empty set of dialogs:

```JavaScript
const { DialogSet } = require('botbuilder-toybox-dialogs');

const dialogs = new DialogSet();
```

Now lets add en `echo` dialog which will echo back anything the user says:

```JavaScript
dialogs.add('echo', [
    function (context) {
        let count = context.state.conversation.count || 1;
        context.reply(`${count}: You said "${context.request.text}"`);
        context.state.conversation.count = count + 1;
        return context.endDialog();
    }
]);
```

This code should look familiar to anyone who's used waterfalls in v3 of the Bot Builder SDK and is nearly verbatim to the echobot logic from the v4 sample.  One key difference is that when you start a dialog it will remain active until its either interrupted by another dialog or explicitly ended using a call to `context.endDialog()`.  If we didn't end this dialog it would be re-run every time a new message is received from the user and since that probably isn't what we want we're explicit ending it when we're done replying to the user.

We have our dialog but now we need to route the message to it. We can do that by updating our bots `onReceive()` handler to contain this fairly boilerplate implementation logic:

```JavaScript
const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            // Continue executing the "current" dialog, if any.
            return dialogs.continueDialog(context).then(() => {
                // Check to see if anyone replied. If not then start echo dialog
                if (!context.responded) {
                    return dialogs.beginDialog(context, 'echo');
                }
            });
        } else {
            context.reply(`[${context.request.type} event detected]`);
        }
    });
```

This logic attempts to first call the active dialog, if there is one. After that runs, if it sees that nothing replied to the user it will start the bots "echo" dialog.  In practice you would probably just want to reply with "I didn't understand" or something here but this works ok for our simple echobot.  Take a look at the onReceive() implementation of the [alarmbot sample](https://github.com/Stevenic/botbuilder-toybox/blob/master/samples/dialogs/alarmbot-ts/src/app.ts) for a more typical implementation pattern.

Now run your bot and test it with the [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator/releases) and you should get the same result as before you add dialogs.

 