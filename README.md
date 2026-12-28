command for concatenating (damn what a word) both files into a single bootable .img file:
python -c "open('voxel.img','wb').write((open('boot.bin','rb').read() + open('main.bin','rb').read()).ljust(8704, b'\x00'))"

command for qemu:
qemu-system-x86_64 -drive format=raw,file=voxel.img

commands for assembling both files:
nasm -f bin main.asm -o main.bin
nasm -f bin boot.asm -o boot.bin
