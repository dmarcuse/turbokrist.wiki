# Making sure everything works
After you've successfully [built](https://github.com/apemanzilla/turbokrist/wiki/Building) the miner, you should give it a shot to make sure everything's working.

Fire up a terminal, cd into the same directory as the turbokrist jar and run this:
```
java -jar turbokrist-cli.jar
```

If it says something along the lines of "Please specify an address with -h.", you're good to go!

NOTE: If you're having trouble with an NVIDIA GPU on Linux, make sure you have the NVIDIA proprietary drivers, as well as the [CUDA SDK](https://developer.nvidia.com/cuda-downloads) installed.

# Setting it up

First off, we need to see what GPUs are available on your system. We can do this by passing `-l` to turbokrist.
I get this output for my dual NVIDIA GTX760Ti cards:
```
                Name |   Signature |   ID
GeForce GTX 760 Ti OEM | -1312098598 |    1
GeForce GTX 760 Ti OEM | -1312098598 |    2
```

The signature is generated from the device type. If you have two of the same GPU, like me, both of those GPUs will have the same signature. The ID is a unique identifier for each GPU connected to your computer. Make sure to write the values down somewhere for each GPU you would like to use for mining, we're going to need them in a moment.

Next, let's specify which address we're mining for. We can do this with the `-h` option. Suppose we wanted to mine for the address `kre3w0i79j`, we would do this:
```
java -jar turbokrist-cli.jar -h kre3w0i79j
```

Now we must specify what GPUs to use for mining. There are several ways to do this depending on your needs:
* Mine with every GPU: Pass `-a`
* Mine with the "best" GPU: Pass `-b` - note that this option may not find the actual best GPU! It tends to prioritize Intel integrated graphics over dedicated graphics processors.
* Mine with certain GPUs: Pass `-d` followed by a list of device IDs (e.g. `-d 1,2,4`)

Finally, we must assign each device type a worksize. The worksize is how many threads are run. The higher, the faster your GPU will mine, to a point. We do this with the `-w` argument. The format is as follows: `-w signature:worksize`. Here's an example: `-w -1312098598:2097152`.

Unfortunately, there is currently no way to automate getting the best worksize for your GPU, so you must do this manually. A good method is this: Take 2^x and start with x = 8. Pass that value as the worksize and keep increasing x until the hashrate does not increase significantly, or you encounter lag or other problems. This is a bit tedious, but there is currently no better way.

For example, on an AMD R9 390, the best worksize seems to be around 2^24, so passing `-w <sig>:16777216` gives good performance.

# Miner behaviour
The miner may sometimes output some messages which are a bit cryptic for users unfamiliar with miner internals. This section explains some of them.

* `Now 463.47 MH/s  |  Avg 462.10 MH/s  |   4 blocks    |   0.91 blocks/minute` - This is the most frequent message you'll see. The first two columns show your hashrate, which is basically how fast you're mining Krist. The more the better! The third column shows how many blocks you have solved. Take the current Krist block reward and multiply it by this value and you get how much Krist you've mined so far. The last column shows an estimate of how many blocks the miner solves in one minute.
* `Mining for block '0000000018d2' - work 14927.` - The last block has changed. This means somebody mined the currently active block. The work is the mining difficulty, the lower it is the longer it takes to get Krist. It will become lower and lower the more Krist is mined.
* `Submitting solution '4fM?1G;D7000' > Success!` - You got some Krist, congratulations! The amount you get varies, so check your recent transactions to see how much you got.
* `Submitting solution 'c2O3CLDE4000' > Rejected.` - The miner submitted a wrong solution. Don't panic, this miner is relatively new and may do this occasionally.