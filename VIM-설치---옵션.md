#### 우분투의 터미널에서 vim 설치 ####
##### vim 패키지 설치시 #####
> sudo apt-get install vim -y
##### vim 패키지 제거시 #####
> sudo apt-get remove vim -y

#### vim 설정하기 ####
##### vi 편집기로 ~./vimrc 파일 열기 #####
> vi ~/.vimrc
##### .vimrc 에 다음의 코드 삽입 #####
```C
set number        
set ai              
set si                 
set cindent            
set shiftwidth=4    
set tabstop=4      
set ignorecase    
set hlsearch    
set expandtab      
set background=dark 
set nocompatible  
set fileencodings=utf-8,euc-kr 
set bs=indent,eol,start    
set history=1000    
set ruler             
set nobackup      
set title             
set showmatch   
set nowrap        
set wmnu           
syntax on 
```