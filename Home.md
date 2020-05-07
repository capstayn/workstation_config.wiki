Welcome to the workstation_config wiki!

# Neomutt

## Encrypting passwords/token with GPG

In order to avoid storing passwords/tokens in mutt configuration files you can
encrypt them with an active GPG key. It's well described
[here](https://pthree.org/2012/01/07/encrypted-mutt-imap-smtp-passwords/)
although in [here](https://gist.github.com/bnagy/8914f712f689cc01c267) some
minor objections about this method are made. Both are worth a read.

If `<enter-command>` is enabled in neomutt, a wily intruder to your neomutt session
could see the passwords by just typing `:$<variable>`. So it might be a good
idea to disable `<enter-command>`. In this case all the rest of commands should
be bound to some key in order to be executed: 

```
neomuttrc
bind generic,alias,attach,browser,editor,index,compose,pager,pgp,postpone ':' noop
```

Quick notes on gpg:
 * To generate gpg keys simply run:
   ```bash
   gpg --full-gen-key
   ```
 * store a passphrase in keepassx,
 * use gpg-agent to cache passwords on active sessions,
   ```
   ~/.gnupg/gpg-agent.conf
   default-cache-ttl 3600
   ```
 * on Arch `gpg-agent` is controlled by
   ```bash
   systemctl --user start/status/etc gpg-agent.socket
   ```

## Changing authentication to OAuth 2

Neomutt has a [preliminary
support](https://neomutt.org/guide/optionalfeatures.html#oauth) for OAuth 2.
Step-by-step procedure is described
[here](https://luxing.im/mutt-integration-with-gmail-using-oauth/).

*Note: I am still not convinced what "protocolar" benefits are offered through
OAuth.*
