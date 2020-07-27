# Speech Recogniser
The Speech Recogniser component identifies full phrase in the spoken language as a person is speaking, and converts them into machine readable format.
This module  mainly uses the google automatic speech recognition and rely on  selenium.WebDriver which follows the W3C Recommendation  https://www.w3.org/TR/webdriver1/ .

The module can send the recognized utterance to other modules using ActiveMQ messages.

# Installation
## Generating OpenSSL certificate
The following command can be used to create the certificate. When asked for
  the certificate information, enter <code>localhost</code> for the
  Common Name/CN; the other values do not matter as much.
 

  openssl req -new -newkey rsa:4096 -days 5000 -nodes -x509 -sha512 -out cert.crt -keyout cert.key

 
  The resulting files must then be converted into a PKCS #12 file. This can be
  done by issuing the following command and entering an empty password.

  openssl pkcs12 -export -in cert.crt -inkey cert.key -out $GRETA_HOME/bin/Common/Data/ASRResources/cert.p12
  
Once the certificate is generated,  it is required to get Chrome to accept the certificate.
   
# Configuration