1. Register as a user on [clojars](https://clojars.org/register) (if you haven't already)
2. Contact an existing member of the "wormbase" group (see this for info about groups), and ask for your username to be added 3.
3. Setup leiningen so that you can [push to clojars](https://github.com/clojars/clojars-web/wiki/Pushing).
4. Setup a GPG key and [configure](https://github.com/technomancy/leiningen/blob/stable/doc/GPG.md) leiningen to use it
5. Edit your project's leiningen profile and ensure the name of your project has a group specifier, e.g:

```clojure
(defproject wormbase/my-project "0.1"
  ;; elided values below, would be filled out in real project
  :dependencies [....]
  ...)
```

5. `lein deploy clojars`

A convenient way to set up GPG keys as per the guide above in step (4.) is to
put the GPG info into your system wide lein user profile:

In ~/.lein/profiles.clj

{:user {
   :singing {:gpg-key "matthew.russell@wormbase.org"} ; @mgrbyte's gpg key uid
}
