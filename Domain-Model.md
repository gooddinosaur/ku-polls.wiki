## Iteration 1 Domain Model
![](https://drive.google.com/file/d/1myIo1N9VK_ZSKwcJo3nK5aO539I5P1va/view?usp=drive_link)
## Iteration 3 Domain Model
![](https://media.discordapp.net/attachments/1155455806628704307/1281854111108567111/ku_poll_domain_class_diagram.png?ex=66dd3b2b&is=66dbe9ab&hm=3a5ae3bc260dd7b2a0211f84af0669dd6ce9bef1d397b101ebeadc5509f0553f&=&format=webp&quality=lossless)
```
def vote(self):
    """return the votes for this choice"""
    return Vote.objects.filter(choice=self).count()
```