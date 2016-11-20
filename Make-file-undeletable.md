How to do it?

Create the file:
```
$ touch deletemeifyoucan:D
```
Protect it:
```
$ sudo chattr +i deletemeifyoucan\:D 
[sudo] password for braiam: 
```
Try to remove it
```
$ rm deletemeifyoucan\:D 
rm: remove write-protected regular empty file ‘deletemeifyoucan:D’? y
rm: cannot remove ‘deletemeifyoucan:D’: Operation not permitted
```
Now try with root:
```
$ sudo rm deletemeifyoucan\:D 
rm: cannot remove ‘deletemeifyoucan:D’: Operation not permitted
```
Unprotect it:
```
$ sudo chattr -i deletemeifyoucan\:D 
```
