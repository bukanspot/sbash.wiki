# Installation
*Just replace `.bashrc`* in your linux. You can copy and paste all off this code:

```
cd ~ && git clone https://github.com/bukanspot/sbash.git
```
```
touch sbash/basha/.basha_secret && cp sbash/build/.bashrc ~ && exec bash -l
```
To change emoticon, you can edit file in `emoticon`. For example:

```
nano ~/sbash/emoticon
```

To edit alias edit file in `basha`. For example:
```
cd ~/sbash/basha/ && ls -l
```
```
nano .basha_short
```