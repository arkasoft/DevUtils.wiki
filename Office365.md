# SMTP Settings for sending mail from a program

The basic SMTP setting is: `outlook.office365.com`


Here is a simple sample code to make things work.  The most important thing is to make sure that the `setFrom` and the authentication emails are the same.  Otherwise, the email will not go and you will get nothing back.

```JAVA
import org.apache.commons.mail.DefaultAuthenticator;
import org.apache.commons.mail.Email;
import org.apache.commons.mail.EmailException;
import org.apache.commons.mail.SimpleEmail;

public class MailTest {

  public static void main(String[] args) {
    Email email = new SimpleEmail();

    //email.setHostName("smtp.office365.com");
    email.setHostName("outlook.office365.com");
    email.setSmtpPort(587);
    email.setAuthenticator(new DefaultAuthenticator("user@domain.com", "password"));
    email.setStartTLSEnabled(true);
    try {
        email.setFrom("user@domain.com");
        email.setSubject("Testing mail");
        email.setDebug(true);
        email.setMsg("This is a test mail from m.outlook.com" );
        email.addTo("rogerg@arkasoft.com");
        email.send();
    } catch (EmailException e) {
        e.printStackTrace();
    }

  }

}