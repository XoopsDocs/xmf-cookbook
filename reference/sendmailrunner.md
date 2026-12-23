# SendmailRunner

_Since XMF 1.3._

`Xmf\Mail\SendmailRunner` passes a finished message to the mail program of the server. It starts the program without a shell and only from a list of known paths. XOOPS uses it when the mail settings say "sendmail".

**Modules don't need this class.** Send mail with `xoops_getMailer()`, which follows the mail settings of the site.

## new SendmailRunner\(\)

The defaults are the common paths of sendmail and compatible programs, and a time limit of 30 seconds.

## discover\(\)

Returns the paths from the list that exist on this server.

## validatePath\(_$path_\)

Returns the real path if the program may be used, otherwise null.

## deliver\(_$sendmailPath_, _$rfc822_, _$envelopeFrom_\)

Sends a complete message with its headers, and waits until the program has finished. Throws a SendmailException if that fails.

After a timeout, nobody knows whether the message was sent. Don't send it again automatically.
