The application EasyMinerCenter includes a web installation wizard. This wizard configures the prefferences of the application and it´s features, so you do not have to manually edit any configuration files.

When you finish the [[Installation]] setup, you should navigate your web browser to the URL {APPLICATION_URL}/install. You should see a graphical user interface of the application. On this page, you can read some notes to the installation wizard steps.

## Database for the application data
The application requires to have an access to a MySQL database. For the installation, the database should be empty - to prevent conflicts with other data tables.

When you use the installation wizard for modification of the parameters of an existing installation of EasyMinerCenter, you should skip the creation of the database!

## Databases for the user data
The application requires to have root access to a database server for automatic creation of user accounts and databases.

## Data mining backends
The application supports more data mining backends. You have to configure at least one data mining backend and fill the prepared URL in the installation wizard.

## Social network logins
The application supports login using a Facebook or Google account. This feature is only optional. If you would like to use it, you need to register the installation of EasyMinerCenter as an application for the selected social network.

### Facebook
To support of login using a Facebook account, you have to register a new Facebook application. You need to get an **App ID** and **Secret Code**.
1. Go to the page: https://developers.facebook.com/docs/apps/register
2. If you do not have a Facebook developer account, you have to configure it.
3. Use the link **Create new Facebook App**. The platform should be **Web page** (WWW).
4. Fill in the application name, the application URL and *skip to the Developer Dashboard* (https://developers.facebook.com/apps)
5. Copy the **App ID** and **App Secret** to the install wizard of EasyMinerCenter.
6. Go to the Facebook application **Settings**. You have to input the application domain and contact e-mail. Optionally, you can also add an application icon and description.
7. On the page **Status & Review**, switch the application to *public mode*. You do not have submit the application to review!

### Google Account

