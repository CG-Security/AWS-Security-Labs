# Lab 14 – Creating a Custom Amazon Machine Image (AMI)

This lab demonstrates how to build an image from a configured instance and use it to launch new ones faster.

---

## Objective

Create an AMI with Apache already installed and launch a new instance from it.

---

## Steps Performed

1. Launched an instance with a user data script that installs Apache.

   ![User data install](images/user-data-install.png)

2. Confirmed that the web server was working.

   ![Apache test page](images/apache-test-page.png)

3. Created an image from the instance, named `DemoImage`.

   ![Image created](images/image-created.png)

4. Launched a new instance from **My AMIs**.

   ![Launch from AMI](images/launch-from-ami.png)

5. Used a shorter script that only writes the web page, because Apache was already in the image.

   ![User data short](images/user-data-short.png)

6. Confirmed that the page loaded.

   ![Web page](images/web-page.png)

---

## Key Takeaways

- A custom AMI speeds up launches because the software is already installed.
- Images are a good way to roll out a secure baseline, including tools such as a vulnerability scanning agent, a SIEM agent, or EDR.
- Remove credentials, keys, and logs before creating an image. Every instance launched from it will contain them.
- Rebuild images regularly so new instances do not start with old vulnerabilities.

---

[Previous: Lab 13](../lab13-ebs-volumes-and-snapshots/README.md) | [All labs](../README.md) | [Next: Lab 15](../lab15-ebs-encryption/README.md)
