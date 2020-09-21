## config 

----- 

### zsh

### ohmyzsh

#### ohmyzsh主题

[Powerlevel10k](https://github.com/romkatv/powerlevel10k)

自定义提示符颜色等可在~/.p10k.zsh中修改

windows所需字体： git clone https://github.com/powerline/fonts.git --depth=1

#### 插件

* [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting/blob/master/INSTALL.md)
* autojump

-----

### tmux

#### 插件

[tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect)

-----

## command

### tcpdump

* 抓http包 tcpdump -i any -s 0 'tcp port http' -w /tmp/http.cap

`-i`指定网卡

-----

修改bash的提示符

```bash
export PS1='[\e[1;4;34;40m][\w \t]$[\e[0m]' // modify shell status
```

颜色设置

```bash
echo $TERM
xterm-256color

for i in {0..255}; do print -Pn "%K{$i}  %k%F{$i}${(l:3::0:)i}%f " ${${(M)$((i%6)):#3}:+$'\n'}; done
```
