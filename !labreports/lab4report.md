# Lab 4 Report - 12/3/26
### CSEN 383
### Zachary Common and Calianna Collins
## Question 1
### Check
```
root@g06:~/lab4# make test
== test1_rw: reading and writing vault files
FATAL: the policy did not start. The last lines of its output:
  | 170: (61) r1 = *(u32 *)(r10 -32)      ; R1=scalar(smin=0,smax=umax=0xffffffff,var_off=(0x0; 0xffffffff)) R10=fp0 fp-32=mmmmmmmm
  | 171: (63) *(u32 *)(r10 -8) = r1       ; R1=scalar(id=9,smin=0,smax=umax=0xffffffff,var_off=(0x0; 0xffffffff)) R10=fp0 fp-8=mmmmscalar(id=9,smin=0,smax=umax=0xffffffff,var_off=(0x0; 0xffffffff))
  | ; perms = bpf_map_lookup_elem(&rules, &key); // error 1 location @ lab4guard.bpf.c:84
  | 172: (18) r1 = 0xffff8cc7069da000     ; R1=map_ptr(map=rules,ks=16,vs=4)
  | 174: (bf) r2 = r6                     ; R2=fp-16 R6=fp-16
  | 175: (85) call bpf_map_lookup_elem#1          ; R0=map_value_or_null(id=10,map=rules,ks=16,vs=4)
  | ; return *perms; // returns 0 if no rule, 1 if read, 2 if write @ lab4guard.bpf.c:86
  | 176: (61) r8 = *(u32 *)(r0 +0)
  | R0 invalid mem access 'map_value_or_null'
  | processed 171 insns (limit 1000000) max_states_per_insn 0 total_states 13 peak_states 13 mark_read 0
  | -- END PROG LOAD LOG --
  | libbpf: prog 'guard_open': failed to load: -EACCES
  | libbpf: failed to load object 'lab4guard_bpf'
  | libbpf: failed to load BPF skeleton 'lab4guard_bpf': -EACCES
  | lab4guard: loading the BPF program failed (-13); the verifier log is above
(all 207 lines are in lab4guard.log)
make: *** [Makefile:33: test] Error 1
```

### Solution
The `caller_perms()` function required a check to ensure that the caller's permissions were set otherwise it could return `NULL`. If they were `NULL`, then the caller would have no rule and would return 0
```c
perms = bpf_map_lookup_elem(&rules, &key); // error 1 location
if (perms == NULL) {return 0;} // map lookup returns NULL if key isnt found
return *perms; // returns 0 if no rule, 1 if read, 2 if write
```

```
root@g06:~/lab4# make test
clang -O2 -g -target bpf -D__TARGET_ARCH_x86 -Wall -Wno-missing-declarations -I. -I/opt/linux/tools/sched_ext/build/include -c lab4guard.bpf.c -o lab4guard.bpf.o
/opt/linux/tools/sched_ext/build/sbin/bpftool gen skeleton lab4guard.bpf.o > lab4guard.skel.h
clang -O2 -g -Wall -I. -I/opt/linux/tools/sched_ext/build/include lab4guard.c /opt/linux/tools/sched_ext/build/obj/libbpf/libbpf.a -lelf -lz -o lab4guard
== test1_rw: reading and writing vault files
  |   rule: /usr/local/bin/vault-reader          r
  |   rule: /usr/local/bin/vault-writer          rw
  |   rule: /root/lab4/test4_overhead            r
  | lab4guard: active, protecting /srv/vault with 3 rule(s). Ctrl-C to stop.
  ...
```

### Explaination
The verifier guarantees that all code can be run without errors, but it does not guarantee that the code returns correct values. Only impossible values are detected (such as NULL values).

### Contributions
Calianna addressed this bug individually.


## Question 2
### Check
```
== test1_rw: reading and writing vault files
  |   rule: /usr/local/bin/vault-reader          r
  |   rule: /usr/local/bin/vault-writer          rw
  |   rule: /root/lab4/test4_overhead            r
  | lab4guard: active, protecting /srv/vault with 3 rule(s). Ctrl-C to stop.
FAIL  reader reads a.txt                           expected OK     got DENIED
FAIL  reader writes a.txt                          expected DENIED got OK
PASS  writer reads a.txt                           expected OK     got OK
PASS  writer writes a.txt                          expected OK     got OK
PASS  other program reads a.txt                    expected DENIED got DENIED
PASS  other program writes a.txt                   expected DENIED got DENIED
  | lab4guard: stopped. 6 decisions about the vault, 3 refused.
4 passed, 2 failed

== test2_list: listing the vault, files outside it
  |   rule: /usr/local/bin/vault-reader          r
  |   rule: /usr/local/bin/vault-writer          rw
  |   rule: /root/lab4/test4_overhead            r
  | lab4guard: active, protecting /srv/vault with 3 rule(s). Ctrl-C to stop.
FAIL  reader lists the vault                       expected OK     got DENIED
FAIL  other program lists the vault                expected OK     got DENIED
FAIL  ls lists the vault                           expected OK     got DENIED
PASS  other program reads /srv/open/c.txt          expected OK     got OK
PASS  other program writes /srv/open/c.txt         expected OK     got OK
  | lab4guard: stopped. 3 decisions about the vault, 3 refused.
2 passed, 3 failed
```

### Solution
As per the specifications of the lab document, users without permission are allowed to read files that are not inside the vault and the vault itself. As a result, the condition to check access needed to change. Additionally, the `need` variable was improperly assigned in each additional condition and required the two cases to be swapped

```c
if (!in_vault(dentry) || is_vault(BPF_CORE_READ(dentry, d_inode))) // Originally !in_vault(dentry) && !is_vailt(BPF_CORE_READ(dentry, d_inode)
    return 0;
if (mode & FMODE_READ)
    need |= PERM_READ; // P2 - Originally PERM_WRITE
if (mode & FMODE_WRITE)
    need |= PERM_WRITE; // P2 - Originally PERM_READ
return decide(need);
```
```
== test1_rw: reading and writing vault files
  |   rule: /usr/local/bin/vault-reader          r
  |   rule: /usr/local/bin/vault-writer          rw
  |   rule: /root/lab4/test4_overhead            r
  | lab4guard: active, protecting /srv/vault with 3 rule(s). Ctrl-C to stop.
PASS  reader reads a.txt                           expected OK     got OK
PASS  reader writes a.txt                          expected DENIED got DENIED
PASS  writer reads a.txt                           expected OK     got OK
PASS  writer writes a.txt                          expected OK     got OK
PASS  other program reads a.txt                    expected DENIED got DENIED
PASS  other program writes a.txt                   expected DENIED got DENIED
  | lab4guard: stopped. 6 decisions about the vault, 3 refused.
6 passed, 0 failed

== test2_list: listing the vault, files outside it
  |   rule: /usr/local/bin/vault-reader          r
  |   rule: /usr/local/bin/vault-writer          rw
  |   rule: /root/lab4/test4_overhead            r
  | lab4guard: active, protecting /srv/vault with 3 rule(s). Ctrl-C to stop.
PASS  reader lists the vault                       expected OK     got OK
PASS  other program lists the vault                expected OK     got OK
PASS  ls lists the vault                           expected OK     got OK
PASS  other program reads /srv/open/c.txt          expected OK     got OK
PASS  other program writes /srv/open/c.txt         expected OK     got OK
  | lab4guard: stopped. 0 decisions about the vault, 0 refused.
5 passed, 0 failed
```

### Explaination
An eBPF program hooks into the kernel, and the guard reviews all requests to read and write. The guard does not look at the security bits of the file, but rather checks the inode and dev the of the requesting file, and blocks if it is incorrect.

### Contributions
This problem was worked on together by both Zack and Calianna. Zack found the issue of the conditions being incorrect and implemented the code while Calianna answered the question.


## Question 3
### Check
```
== test3_modify: creating, deleting, moving and linking vault files
  |   rule: /usr/local/bin/vault-reader          r
  |   rule: /usr/local/bin/vault-writer          rw
  |   rule: /root/lab4/test4_overhead            r
  | lab4guard: active, protecting /srv/vault with 3 rule(s). Ctrl-C to stop.
PASS  reader creates new.txt                       expected DENIED got DENIED
PASS  other program creates x.txt                  expected DENIED got DENIED
PASS  writer creates new.txt                       expected OK     got OK
FAIL  other program deletes b.txt                  expected DENIED got OK
FAIL  other program moves emptydir out             expected DENIED got OK
FAIL  other program links a.txt out                expected DENIED got OK
PASS  writer deletes a.txt                         expected OK     got OK
  | lab4guard: stopped. 4 decisions about the vault, 2 refused.
4 passed, 3 failed
```

### Solution
```c
SEC("lsm/inode_link")
int BPF_PROG(guard_link, struct dentry *old_dentry, struct inode *dir, struct dentry *new_dentry)
{
    return (in_vault(old_dentry) || in_vault(new_dentry)) ? decide(PERM_WRITE) : 0;
}

SEC("lsm/inode_unlink")
int BPF_PROG(guard_unlink, struct inode *dir, struct dentry *dentry)
{
    return in_vault(dentry) ? decide(PERM_WRITE) : 0;
}

SEC("lsm/inode_rename")
int BPF_PROG(guard_rename, struct inode *old_dir, struct dentry *old_dentry, struct inode *new_dir, struct dentry *new_dentry)
{
    return (in_vault(old_dentry) || in_vault(new_dentry)) ? decide(PERM_WRITE) : 0;
}
```
```
== test3_modify: creating, deleting, moving and linking vault files
  |   rule: /usr/local/bin/vault-reader          r
  |   rule: /usr/local/bin/vault-writer          rw
  |   rule: /root/lab4/test4_overhead            r
  | lab4guard: active, protecting /srv/vault with 3 rule(s). Ctrl-C to stop.
PASS  reader creates new.txt                       expected DENIED got DENIED
PASS  other program creates x.txt                  expected DENIED got DENIED
PASS  writer creates new.txt                       expected OK     got OK
PASS  other program deletes b.txt                  expected DENIED got DENIED
PASS  other program moves emptydir out             expected DENIED got DENIED
PASS  other program links a.txt out                expected DENIED got DENIED
PASS  writer deletes a.txt                         expected OK     got OK
```

### Explaination
1. They printed:
- EPERM
- OK 
```
1255039 -rw-r--r-- 2 root root 7 Nov 25 23:20 /srv/open/a2.txt
1255039 -rw-r--r-- 2 root root 7 Nov 25 23:20 /srv/vault/a.txt
```
- OK
2. If the link is already created, the read still goes through.
3. A file that protects all files would have to read every inode entry and compare them with those inside the vault.

### Contributions
This problem was worked on together by both Zack and Calianna. Zack created the three hooks while Calianna performed the test and answered the question.


## Question 4
### Explaination
Cat, head, and od could all read the file, but cp could not read it. The first three all have the same inode number, but cp has a different inode number. Files with different names which resolve to the same inode number inherit that files access.

### Contributions
This question was completed by Calianna.


## Question 5
### Check
```
root@g06:~/lab4# make overhead
./test4_overhead
== test4_overhead: ns per open()+close(), 200000 pairs per measurement
no policy  round 1:  outside the vault   962.0 ns   inside the vault   990.1 ns
no policy  round 2:  outside the vault   976.4 ns   inside the vault   897.1 ns
no policy  round 3:  outside the vault   896.3 ns   inside the vault   903.8 ns
no policy  round 4:  outside the vault   899.8 ns   inside the vault   900.9 ns
no policy  round 5:  outside the vault   901.1 ns   inside the vault   899.9 ns
  |   rule: /usr/local/bin/vault-reader          r
  |   rule: /usr/local/bin/vault-writer          rw
  |   rule: /root/lab4/test4_overhead            r
  | lab4guard: active, protecting /srv/vault with 3 rule(s). Ctrl-C to stop.
policy on  round 1:  outside the vault   970.1 ns   inside the vault  1051.9 ns
policy on  round 2:  outside the vault   946.3 ns   inside the vault  1033.1 ns
policy on  round 3:  outside the vault   936.5 ns   inside the vault  1031.0 ns
policy on  round 4:  outside the vault   960.6 ns   inside the vault  1024.5 ns
policy on  round 5:  outside the vault   951.1 ns   inside the vault  1025.4 ns
  | lab4guard: stopped. 1000000 decisions about the vault, 0 refused.
```

### Explaination
This test was conducted, as far as we are aware, with only our group currently connected to the server. This should mean that our results are as realistic as we can possibly obtain.

#### Policy Off
- Outside Vault: 901.1ns
- Inside Vault:  900.0ns

#### Policy On
- Outside Vault: 951.1ns
- Inside Vault:  1031.0ns

The extra time comes from the guard, which reviews file accesses to make sure they are allowed into the vault. Since it views all file reads and writes, accesses outside the vault still pay extra time just to confirm access into the vault is not required.

### Contributions
The timings for this question were generated by Zack while Calianna translated the information to this lab report.