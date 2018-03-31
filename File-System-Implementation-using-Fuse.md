We have defined our own Data Structure for the file system. Below are the prototypes used to implement the same.

`#define FUSE_USE_VERSION 31
#define BLOCK_SIZE 512
#define T_BLOCKS 15`

### Structure to define file information wrt parameters of the stat structure
`struct fileinfo
{
    int fileId;
    off_t offset;
    size_t size;
    mode_t mode;
    blkcnt_t blockcount;
    blksize_t block_size;
    int blockno[4];
    int uid;
    int gid;
};`

### Structure to define the file
`struct file
{
    char fname[50];    
    struct fileinfo *fil;
    unsigned int  fd_count;
};`

### Structure to define directory
`struct directry
{
    char dname[50];
    int dirId;
    mode_t mode;
    struct file **f;
    int filecount;
    struct directry *next;
    int uid;
    int gid;
};`


### Structure to define blocks
`struct block
{
    int blockno;
    int valid;
    void * data;
    size_t size;
    size_t current_size;
};`

### Structure to define superblocks
`struct superblock
{
    int totalblocks;    
    int totalfreeb;
    int freeblocknos[12];
};`

### Structure to define root
`struct root
{
    struct directry * dir;
    struct file ** files;
    int filecount;
    int dircount;
    int uid;
    int gid;
    mode_t mode;
};`




