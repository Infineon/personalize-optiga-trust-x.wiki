<a name="top"></a>

[tocstart]: # (toc start)

  * [Issuing Certificates with OpenSSL](#issuing_certificates_openssl)
  * [Issuing Certificates with AWS IoT Core](#issuing_certificates_awsiotcli)

[tocend]: # (toc end)

<a name="issuing_certificates_openssl"></a>
# Issuing Certificates with OpenSSL

[Top](#top)

<a name="issuing_certificates_awsiotcli"></a>
# Issuing Certificates with AWS IoT Core

Using this repository you can generate a new CSR which can be used to issue a new X.509 certificate signed by an AWS IoT Core Server.
For this you need to install an [AWS Command Line Interface](AWS Command Line Interface) which is availble as a packet for many platforms; e.g. it can be installed on Raspberry Pi by using the following [guidance](https://iotbytes.wordpress.com/aws-iot-cli-on-raspberry-pi/) [_Note: you need to have a valid AWS account for this_].

Assuming that you:
* Connected OPTIGA™ Trust X to the main board
  * if you OPTIGA™ Trust X board has reset and power control lines, you need to define them in the [pal_ifx_i2c_config.c](https://github.com/Infineon/optiga-trust-x/blob/7bb45810fe166e74683aa74fdd2394a1744c455e/pal/linux/pal_ifx_i2c_config.c#L46) file
  * An example connection with OPTIGA™ Trust X Evaluation Kit Adapter and RPi3 is following (OPTIGA™ Trust X on the left side, RPi3 on the right side):
    * VDD 3.3v [Pin# 37] - 3.3v PWR [Pin# 1]
    * SDA [Pin# 31] - I2C1 SDA [Pin# 3]
    * SCL [Pin# 29] - I2C1 SCL [Pin# 5]
    * RST [Pin# 27] - RST [Pin# 11]
    * VCC [Pin# 26] - 3.3v VCC [Pin# 13]
    * GND [Pin# 35] - GND [Pin# 39]
    * VCC line is required to control whether the security chip will be powered up or not.
* Have AWS CLI interface on your RPi
* Have executables available after building the code from sources as describe above 

```console
pi@raspberrypi:~/personalize-optiga-trust-x/executables $ sudo ./optiga_generate_csr -f /dev/i2c-1 -o ../IO_files/optiga.csr -i ../IO_files/config.jsn
Data read:
{
        "CN":   "AWS IoT Certificate",
        "O":    "Infineon Technologies AG",
        "C":    "DE",
        "ST":   "Germany"
}
CN=AWS IoT Certificate,O=Infineon Technologies AG,C=DE,ST=Germany
OPTIGA(TM) Trust X initialized.
Keypair generated.
Public key is
04A9A8AADE3AED513FBCFFDC276E89F245B70B380B3D9DB81F19BD3A56C8C11889B963582D2CFCC383229DF708C5060C3DE8B1F9F13E1FDAEE901330B117EF
  . Checking subject name...
  . Loading the private key ...
  . Writing the certificate request ...
OPTIGA(TM) Trust X Signature generation
304502205C4F90D147D511E3A36445E35BC251EA9EDD02E712B36D8EA7E8677F85EDDBB2022100F7630F847048CAFBC3D04285F3A229E4579478E23DC9855649997E0BD310 Size 71
ok
```

```console
pi@raspberrypi:~/personalize-optiga-trust-x/executables $ cd ../IO_files
pi@raspberrypi:~/personalize-optiga-trust-x/IO_files $ aws iot create-certificate-from-csr --region <your-region-eg-us-east-2> --certificate-signing-request file://optiga.csr --set-as-active
{
    "certificateArn": "arn:aws:iot:us-east-2:<account-id>:cert/2a8dc85a6c1c9e54446c96b1156505713f1204589e98082a21dd77b526ddc649",
    "certificatePem": "-----BEGIN CERTIFICATE-----\nMIIC0DCCAbigAwIBAgIUUHauGeCjmAZ1A5FfTlg0tdqplAYwDQYJKoZIhvcNAQEL\nBQAwTTFLMEkGA1UECwxCQW1hem9uIFdlYiBTZXJ2aWNlcyBPPUFtYXpvbi5jb20g\nSW5jLiBMPVNlYXR0bGUgU1Q9V2FzaGluZ3RvbiBDPVVTMB4XDTE4MTIwMzExMzIx\nMloXDTQ5MTIzMTIzNTk1OVowYDEcMBoGA1UEAxMTQVdTIElvVCBDZXJ0aWZpY2F0\nZTEhMB8GA1UEChMYSW5maW5lb24gVGVjaG5vbG9naWVzIEFHMQswCQYDVQQGEwJE\nRTEQMA4GA1UECBMHR2VybWFueTBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABKmo\nqt467VE/vP/cJ26J8kW3CzgLPZ24Hxm9OlbgcMjBGIm5Y1gtLPzDgyKd9wjFBgw9\n6LH58T4f2u6QEzCxF++jYDBeMB8GA1UdIwQYMBaAFJBlzDdR/Bj38EHXlSbFxD8B\nBoY8MB0GA1UdDgQWBBQuV99UXBw8gKzEATJYYmTqOgXXJDAMBgNVHRMBAf8EAjAA\nMA4GA1UdDwEB/wQEAwIHgDANBgkqhkiG9w0BAQsFAAOCAQEAEZDlgBfXeB+uO8bq\nTozU7Em8sSjSh7S7JoTH0BYR+7/Y4BX/ENEF3Pj3LgQfs2ybG6bY4SawGL7J+J5Z\neZbt1ycOJFTanzJcLdid0CjLYFmzJM5doOac2r4Q0fXspx5Cc7tO2ZLtkeIqIi8C\nc5kCgy7NY2cR6okuOzC+hf1OXnRfcTmxidN/r958GKbav+Q1FTSUNUMJgje/xkB+\nZV8QgfYgQlC58D1nqIK4y9t/0qIpUO0bgfSJSyjw6KcC3Hu8GdLUVbI1WnGlvGYj\nph3JvHrhAcBP4ryT4jl7r+ZazJdeo7dF9nJgjQtXduiknF/yVEzqrCYrKxLPC7WD\nIsRITg==\n-----END CERTIFICATE-----\n",
    "certificateId": "2a8dc85a6c1c9e54446c96b1156505713f1204589e98082a21dd77b526ddc649"
}
```

```console
pi@raspberrypi:~/personalize-optiga-trust-x/IO_files $ aws iot describe-certificate --region <your-region-eg-us-east-2> --certificate-id 2a8dc85a6c1c9e54446c96b1156505713f1204589e98082a21dd77b526ddc649 --output text --query certificateDescription.certificatePem > optiga.pem
```

```console
pi@raspberrypi:~/personalize-optiga-trust-x/IO_files $ cat optiga.pem
-----BEGIN CERTIFICATE-----
MIIC0DCCAbigAwIBAgIUUHauGeCjmAZ1A5FfTlg0tdqplAYwDQYJKoZIhvcNAQEL
BQAwTTFLMEkGA1UECwxCQW1hem9uIFdlYiBTZXJ2aWNlcyBPPUFtYXpvbi5jb20g
SW5jLiBMPVNlYXR0bGUgU1Q9V2FzaGluZ3RvbiBDPVVTMB4XDTE4MTIwMzExMzIx
MloXDTQ5MTIzMTIzNTk1OVowYDEcMBoGA1UEAxMTQVdTIElvVCBDZXJ0aWZpY2F0
ZTEhMB8GA1UEChMYSW5maW5lb24gVGVjaG5vbG9naWVzIEFHMQswCQYDVQQGEwJE
RTEQMA4GA1UECBMHR2VybWFueTBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABKmo
qt467VE/vP/cJ26J8kW3CzgLPZ24Hxm9OlbgcMjBGIm5Y1gtLPzDgyKd9wjFBgw9
6LH58T4f2u6QEzCxF++jYDBeMB8GA1UdIwQYMBaAFJBlzDdR/Bj38EHXlSbFxD8B
BoY8MB0GA1UdDgQWBBQuV99UXBw8gKzEATJYYmTqOgXXJDAMBgNVHRMBAf8EAjAA
MA4GA1UdDwEB/wQEAwIHgDANBgkqhkiG9w0BAQsFAAOCAQEAEZDlgBfXeB+uO8bq
TozU7Em8sSjSh7S7JoTH0BYR+7/Y4BX/ENEF3Pj3LgQfs2ybG6bY4SawGL7J+J5Z
eZbt1ycOJFTanzJcLdid0CjLYFmzJM5doOac2r4Q0fXspx5Cc7tO2ZLtkeIqIi8C
c5kCgy7NY2cR6okuOzC+hf1OXnRfcTmxidN/r958GKbav+Q1FTSUNUMJgje/xkB+
ZV8QgfYgQlC58D1nqIK4y9t/0qIpUO0bgfSJSyjw6KcC3Hu8GdLUVbI1WnGlvGYj
ph3JvHrhAcBP4ryT4jl7r+ZazJdeo7dF9nJgjQtXduiknF/yVEzqrCYrKxLPC7WD
IsRITg==
-----END CERTIFICATE-----
```

```console
pi@raspberrypi:~/personalize-optiga-trust-x/IO_files $ openssl x509 --in optiga.pem --inform PEM --out optiga.der --outform DER
```

```console
pi@raspberrypi:~/personalize-optiga-trust-x/IO_files $ sudo ../executables/optiga_upload_crt -f /dev              /i2c-1 -c optiga.der
OPTIGA(TM) Trust X initialized.

********************    Certificate read        ********************
Length: 724

********************    Parsing certificate     ********************
cert. version     : 3
serial number     : 50:76:AE:19:E0:A3:98:06:75:03:91:5F:4E:58:34:B5:DA:A9:94:06
issuer name       : OU=Amazon Web Services O=Amazon.com Inc. L=Seattle ST=Washington C=US
subject name      : CN=AWS IoT Certificate, O=Infineon Technologies AG, C=DE, ST=Germany
issued  on        : 2018-12-03 11:32:12
expires on        : 2049-12-31 23:59:59
signed using      : RSA with SHA-256
EC key size       : 256 bits
basic constraints : CA=false
key usage         : Digital Signature

********************    END     ********************

********************    Writing certificate     ********************

Certificate successfully written

********************    END     ********************
```

[Top](#top)