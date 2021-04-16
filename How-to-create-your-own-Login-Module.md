[Wiki Home](https://github.com/kylon/Sharedown/wiki)

---

**Sharedown** login mdoules allow you to define custom logic to automatically perform the login operation for your tenant.

Feel free to open a new **Pull Request** to include your login module in **Sharedown**.

**Please note that login data is NOT saved by Sharedown**!

## How to make Sharedown custom login modules

#### Go to sharedown/loginModules

This is the folder where **_Sharedown login modules_** reside.

![](loginmodulefold.png)

**loginModule.js**

This is the core class used by **Sharedown** to set/get login modules and populate the UI.

**Basic.js**

This is the default login module with no login logic (ie manual login required).

You will extend this class to implement your module.

**SimpleUniversity.js**

This is a custom login module for automatic login.

You can use this as an example.

---
#### Create a new login module

```
const basic = require('./Basic');

class MyLoginModule extends basic.BasicLogin {
    constructor() {
        super();
    }

    async doLogin(puppeteerPage, loginData) {
    }
}

module.exports = MyLoginModule;
```

---

#### Define the inputs required by your login module in _constructor()_
```
registerField(sharedownUIInputLabel, inptType= InputType.Text, sharedownUIInputDescription = '')
```

The **_registerField_** function adds your inputs in **Sharedown** settings, when your login module is selected.

The first argument, a string, represents the label of the input.

The second argument, a _InputType_ (see _**Basic.js**_), represents the type of the input.

The third argument, a string, is optional, and it represents a help message.

Here is an example:

We are adding two custom inputs for the user to type his/her login data.

```
constructor() {
        super();
        this.registerField('Username', basic.InputType.Text, 'Your username');
        this.registerField('Password', basic.InputType.Password);
    }
```

The order the **registerField** calls appear, will define the **index** of the input later.

For example, the **Username** input will be indexed **0**, **Password** index wil be **1**.

**Index starts from zero**!

Here is the result in **Sharedown** UI (_SimpleUniversity_):

![](loginmodulefieldsui.png)

---

#### Implement your custom logic in _doLogin()_

**doLogin** function takes two arguments: **puppeteerPage** and **loginData**.

**loginData**:

This is a javascript object.

It contains your inputs value provided by the user in **Sharedown** settings.

You can access the values by the _Field**N**_ property.

Replace **N** with the index of your input.

Here is an example (based on _SimpleUniversity_):

```
async doLogin(puppeteerPage, loginData) {
        // wait for page load
        await puppeteerPage.waitForNavigation({waitUntil: 'networkidle2'});

        // wait for a text input to be loaded
        await puppeteerPage.waitForSelector('input[type="text"]');

        // focus the input
        await puppeteerPage.focus('input[type="text"]');

        // type the user value (in this case, Username)
        await puppeteerPage.keyboard.type(loginData.field0);

        await puppeteerPage.waitForSelector('input[type="password"]');
        await puppeteerPage.focus('input[type="password"]');
        await puppeteerPage.keyboard.type(loginData.field1);
        await puppeteerPage.click('input[type="submit"]');
    }
```

see [Puppeteer](https://github.com/puppeteer/puppeteer) docs for more info.

---

#### Add your Login Module to Sharedown

To use your module in **Sharedown**, you must add it to the list of its modules.

Open the **loginModule.js** file and add it to **#modules**

![](moduleslist.png)

This is the string the user will see in **Sharedown** settings

Then add it to **setLoginModule()** function