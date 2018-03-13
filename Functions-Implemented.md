## PHASE 1:

Using fuse open,read,write, create,unlink functions are implemented.
Mkdir and rmdir functions for directories are implemented.

* static void *file_init(struct fuse_conn_info *conn,struct fuse_config *cfg)
The first function that is called when the file system is mounted. It calls the persistent() function to restore the file system. For the first mount, this call to persistent() returns 0, since the binary file is empty. It initializes fileroot in this case. 

* int searchroot(const char *path,struct file **file_t,struct directry **dir,int s)
Given a path, search for the file.
If file is not in the root (s = 1) it will search in the directory
If s = 0, it returns the directory structure containing that file.

* int searchdir(struct directry * d,const char *name,struct file **file_t)
Search for the file in the directory.
If it doesn’t exist, return -1

* static int file_mkdir(const char *path, mode_t mode)
Creates a directory.
Extract the name of the directory. Initialize the directory structure, and link it to the data structure. If the directory with the same name already exists, return error.

* static int file_open(const char *path, struct fuse_file_info *fi)
Open a file. 
Increments the pointer count to that file.

* static int file_getattr(const char *path, struct stat *stbuf,struct fuse_file_info *fi)
Get file/directory attributes.
Check if given path is a file, or directory or a file within a directory.
Fills the stat structure for the file/directory if it exists, else returns noentry.

* int file_rmdir(const char *path)
Remove directory.
Traverses through the data structure to find the directory to be removed.
Unlink it from the data structure.

* int file_unlink(const char *path)
Remove a file.
First check if the file is in root, or in a directory.
Traverse through the directory/root to find the file to be removed.
Unlink it from the data structure

* static int file_readdir(const char *path, void *buf, fuse_fill_dir_t filler,off_t offset, struct fuse_file_info *fi, enum fuse_readdir_flags flags)
Read Directory.
Based on the given path, fills the stat buffer.
The given path can be for a root or a directory. In the first case, it fills the details about the files and directories in the root. In the second case, it only fills the file details for the corresponding directory.

* int file_create(const char *path, mode_t mode,struct fuse_file_info * fi)
Create File.
If file already exists, return error.
Else, checks the path to find if the file to be created is in the root or inside a directory. 
Initialize the file attributes respectively and link it to the data structure.

* static int file_read(const char *path, char *buf, size_t size,off_t offset, struct fuse_file_info *fi)
Reading File.
If the offset exceeds the file size, read fails.
Else, calculates the available size of data to be read. Then calculates the block index from which the read has to take place. Read is completed.

* static int file_write(const char *path, const char *buf, size_t size, off_t offset, struct fuse_file_info *fi)
Write in the file. 
Calculate the required number of blocks to write.
If file already has the required number of blocks, then it writes, else allocates the extra blocks from the freeblocks in the superblock. Next, writes the contents.

## PHASE 2:
Structure of superblock and blocks created.
Read block() and write block() functions are implemented.

* int initialize()
Initializes blocks and superblock.

* int read_block(int blocknr, char *buf,off_t new_off,off_t off,size_t n)
Given a block number and offset, read from the block. If block no. is greater than total blocks or no. of bytes to be read is greater than block size, return -1 (error) otherwise, read.

* int write_block(int blocknr,const char *buf,off_t new_off,off_t off,size_t n)
Given a block number and offset, write in the block. If block no. is greater than total blocks or no. of bytes to be written is greater than block size, return -1 (error) otherwise, write.

## PHASE 3:

File system structure is made persistent by writing the entire structure to binary file when unmounting. 

* int persistent()
Open the existing binary file to restore the file system. The reads happen in the following order:
Reads root directories and files within them,
Reads the superblocks,
Reads only root files.
Called by init function.

* void file_destroy(void *private_data)
Destroy the file.
Open a binary file to write the file system created. The writes happen in the following order:
Write root directories and files within them,
Write the superblocks,
Write only root files.
Close the file.
This function is called before unmounting the file system.




* 



