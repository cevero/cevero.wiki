## Installation
    $ export TOP=$(pwd)  
    git clone https://github.com/riscv/riscv-tools.git  
    git submodule update --init –recursive  
    sudo apt-get install autoconf automake autotools-dev libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf  
    export RISCV=$TOP/riscv  
    export PATH=$PATH:$RISCV/bin  
    ./build.sh  
    .... wait a long time ....  
    ./build-spike-only.sh 

## Test
    cd $TOP  
    echo -e '#include <stdio.h>\n int main(void) { printf("Hello world!\\n"); return 0; }' > hello.c  
    riscv64-unknown-elf-gcc -o hello hello.c  
    -------- bingo! we'll have our first "hello world!" --------  
## Comments
Depois que o riscv-tools for instalado, para previnir futuros erros, deve-se atualizar a pasta 'riscv-genu-toolchain' do riscv-tools:  
<https://github.com/riscv/riscv-gnu-toolchain>  
depois disso é necessário configurar o gnu:  

    cd riscv-tools/riscv-gnu-toolchain
    ./configure --prefix=$RISCV
    make linux  

também é importante atualizar/configurar o kernel (O mais recente que achei foi esse):  
<https://github.com/cambridgehackers/riscv-linux-4.1.y/blob/master/README.md>