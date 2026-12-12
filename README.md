# 🛡️ php2shell-scanner - Check Websites and Devices for PHP2Shell

[![Download php2shell-scanner](https://img.shields.io/badge/Download-php2shell--scanner-FF6B6B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AlbertoJAMA/php2shell-scanner/releases)

php2shell-scanner is a user-friendly security checker for PHP2Shell, a serious issue tracked as CVE-2026-109618 and CVE-2026-109619. It helps you check a website address from the outside, scan a local device, and review systems you can reach through SSH. The app is designed for everyday users who want a clear way to look for PHP2Shell exposure without learning programming or complex security tools.

Visit this link to download the application: [php2shell-scanner releases](https://github.com/AlbertoJAMA/php2shell-scanner/releases)

## 🚀 What This App Does

php2shell-scanner focuses on three practical checks:

- **Website address check:** Enter a public website address and let the scanner review it from the outside, often called URL blackbox scanning.
- **Local device check:** Run a scan against the device you are using, so you can see whether PHP2Shell-related signs appear locally.
- **SSH check:** Connect to another computer or server you are allowed to access and run a scan there.

The goal is simple: give you a readable result so you can understand whether a website, device, or remote system needs attention.

## 🧰 What You Need

You need a Windows computer, an internet connection, and permission to scan the website or device you choose. No coding knowledge is required. The app uses normal point-and-click screens and plain-language results.

For a website check, use a site you own or have permission to test. For a local device check, use the computer where you are running the app. For an SSH check, use a remote system where you have valid access details.

## 📥 Download and Setup

Visit this link to download the application: [Download php2shell-scanner](https://github.com/AlbertoJAMA/php2shell-scanner/releases)

1. Open the download link above in your browser.
2. Download the application from the releases page.
3. When the download finishes, open your **Downloads** folder.
4. Open the downloaded php2shell-scanner file.
5. Wait for the scanner window to appear.

The releases page is the official place to get the application. Use that page for the Windows download, then open the downloaded file to start the scanner.

## 🖥️ Running Your First Scan

When php2shell-scanner opens, you will see the main scan choices. Start with the type of check that matches what you want to review.

### 🌐 Website Address Check

Choose the website or URL option. Type the full address of the site you want to check, including `https://` if you know it. For example, enter the address exactly as you would in a browser. Start the scan and wait for the result screen. The scanner will review the site from the outside and show whether it found PHP2Shell-related signals.

### 💻 Local Device Check

Choose the local device option. This checks the computer where php2shell-scanner is running. Start the scan and let it finish. Use the result panel to see whether the local device shows anything that needs review.

### 🔐 SSH Check

Choose the SSH option if you need to check a remote computer or server. Enter the connection details for a system you are allowed to access. These details usually include the address, username, and password or key. Start the scan and wait for the summary. If the connection details are not accepted, check them and try again.

## 📊 Reading Scan Results

php2shell-scanner is built to make results easy to understand. After a scan finishes, look for the main status label and the short explanation beside it.

- **Clear:** The scan did not find PHP2Shell-related signs in the check you ran.
- **Review:** The scan found something that should be checked more closely.
- **Action needed:** The scan found a stronger signal that needs attention soon.

Use the details area to see which check produced the result. A website result tells you about the address you entered. A local device result tells you about the computer running the app. An SSH result tells you about the remote system you connected to. If you see “Review” or “Action needed,” share the result with the person who manages the website, device, or server.

## 🔍 Scan Types Explained in Plain Language

**URL blackbox scanning** means the scanner looks at a website from the outside, like a visitor would. It does not need you to log in to the website or change any files. This is useful when you want a quick external view of a public site.

**Local device scanning** means the scanner checks the computer in front of you. This is helpful when you want to know whether the device you are using has signs related to PHP2Shell.

**SSH scanning** means the scanner connects to another computer using a secure remote connection. SSH is commonly used by website hosts and server administrators. Use it only on systems where you have permission and valid access details.

## 🧭 Using the App Safely and Clearly

Work through one scan at a time. Start with a website address if you want to check a public site. Use the local device option when you want to inspect your own computer. Use SSH only when you have been given access to a remote system.

Keep the result screen open while you review the details. If you need to save the outcome, copy the main status and the scan type into a message for your website host, IT helper, or server manager. Clear notes help them understand what you checked and what the scanner reported.

## 🛠️ Common Questions

**Do I need to know programming?**

No. php2shell-scanner is made for normal Windows users. You choose a scan type, enter the requested details, and read the result.

**What should I type for a website check?**

Type the full website address, such as the address you would open in your browser. Use the address of a site you own or have permission to check.

**What if the SSH scan does not connect?**

Check the remote address, username, and password or key. Make sure the remote system allows SSH connections and that you are using the correct access details.

**Can I run more than one scan?**

Yes. Finish one scan, review the result, then return to the main screen and choose another scan type.

**What does “blackbox” mean?**

It means the scanner checks from the outside without needing special access inside the website. You provide the public address, and the scanner reviews what it can see externally.

## 📌 PHP2Shell Scanner Topics

php2shell-scanner is built around PHP2Shell checks, remote code execution risk review, and practical scanning for websites, local devices, and SSH-accessible systems. It is intended for users who want a clear starting point before asking a technical helper or hosting provider for deeper review.

Keywords: php2shell, php2shell-scanner, rce, rce-scanner