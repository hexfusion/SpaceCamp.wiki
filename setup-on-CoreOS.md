* ~$ sudo groupadd rkt
* ~$ sudo rkt install
* ~$ sudo rkt run --insecure-skip-verify docker://monsantoco/min-jessie #bring in jessie min container
* ~$ sudo rkt image extract sha512-d417c38ec490276b1c797d42e410fcba4a1a33a210647a058cb764bad28185b2 jessie-min