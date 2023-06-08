## 実行結果

```
___error
___stack_chk_fail
___stack_chk_guard
_access
_add_history
_chdir
_close
_dup
_dup2
_execve
_exit
_fork
_free
_fstat$INODE64
_getcwd
_malloc
_memcpy
_memset
_open
_perror
_pipe
_read
_readline
_rl_catch_signals
_rl_done
_rl_event_hook
_rl_on_new_line
_sigaction
_strerror
_unlink
_waitpid
_write
dyld_stub_binder
```

## (参考: memcpyを使ってる場所)
```sh
kfujita@c1r14s5:~/projects/minishell% find . -name '*.c' -exec grep -n memcpy \{\} /dev/null \;
./.tests/test_serializer.c:92:	memcpy(buf, elem->elem_top, elem->len);
./libft/ft_mem/ft_memcpy.c:4:/*   ft_memcpy.c                                        :+:      :+:    :+:   */
./libft/ft_mem/ft_memcpy.c:15:void	*ft_memcpy(void *dst, const void *src, size_t n)
./srcs/build_cmd/build_cmd.c:43:		ft_memcpy(dst, elem->p_malloced, len);
./srcs/build_cmd/build_cmd.c:50:		ft_memcpy(dst, elem->elem_top, elem->len);
./srcs/build_cmd/elems_make_flat.c:39:		ft_memcpy(dst + i, &elem_to_set, sizeof(t_cmd_elem));
./srcs/heredoc/create_tmpfile.c:54:	ft_memcpy(*fname_save, tmpdir, tmpdir_len);
./srcs/heredoc/create_tmpfile.c:57:	ft_memcpy(*fname_save + tmpdir_len, TMPFN_HEAD, sizeof(TMPFN_HEAD));
./srcs/validator/validate_red_fname.c:74:		ft_memcpy(buf, top, str_len);
kfujita@c1r14s5:~/projects/minishell% 
```