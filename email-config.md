open common/config/main-local.php file and add mailer component.

`
            'mailer' => [
                'class' => 'yii\swiftmailer\Mailer',
                'viewPath' => '@common/mail',
                'useFileTransport'=> false,
                'transport' => [
                    'class' => 'Swift_SmtpTransport',
                    'host' => 'smtp.gmail.com',
                    'username' => 'your_email@gmail.com',
                    'password' => 'your password',
                    'port' => '587',
                    'encryption' => 'tls',
                ],
`

### Create App Password
1) Create App Password to be use by your system (https://security.google.com/settings/security/apppasswords).
2) selected Others (custom name) and clicked generate.
Went to my env file in laravel and edited this
`
'username' => 'your_email@gmail.com',
'password' => 'thepasswordgenerated'
`