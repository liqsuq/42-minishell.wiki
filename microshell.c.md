※未完成

```
#include <stdlib.h>
#include <unistd.h>
#include <string.h>
#include <sys/wait.h>

static void	ft_putstr_fd(char *str, int fd)
{
	while (*str)
		write(fd, str++, 1);
}

static void	fatal_error(void)
{
	ft_putstr_fd("error: fatal\n", 2);
	exit(1);
}

static pid_t	xfork(void)
{
	pid_t pid = fork();
	if (pid < 0)
		fatal_error();
	return (pid);
}

static void	xpipe(int *fd)
{
	if (pipe(fd) < 0)
		fatal_error();
}

static void	xdup2(int oldfd, int newfd)
{
	if (dup2(oldfd, newfd) < 0)
		fatal_error();
}

static void	xclose(int fd)
{
	if (close(fd) < 0)
		fatal_error();
}

static void	move_fd(int src, int dst)
{
	xdup2(src, dst);
	xclose(src);
}

static void builtin_cd(int argc, char **argv)
{
	if (argc != 2)
	{
		ft_putstr_fd("error: cd: bad arguments\n", 2);
		exit(1);
	}
	if (chdir(argv[1]) < 0)
	{
		ft_putstr_fd("error: cd: cannot change directory to ", 2);
		ft_putstr_fd(argv[1], 2);
		ft_putstr_fd("\n", 2);
		exit(1);
	}
	exit(0);
}

static int is_pipe(char *str)
{
	if (str == NULL)
		return (0);
	return (!strcmp(str, "|"));
}

static int	exec_cmd(char **argv, int start, int end, char **env)
{
	argv[end] = NULL;
	execve(argv[start], &argv[start], env);
	ft_putstr_fd("error: cannot execute ", 2);
	ft_putstr_fd(argv[start], 2);
	ft_putstr_fd("\n", 2);
	exit(1);
}

static int run_cmds(char **argv, char **env, int start, int prev_pipe)
{
	int end = start;
	int pipe_fd[2];
	pid_t pid;
	
	while (argv[end] && strcmp(argv[end], "|") && strcmp(argv[end], ";"))
		end++;
	if (is_pipe(argv[end]))
		xpipe(pipe_fd);
	pid = xfork();
	if (pid == 0)
	{
		if (prev_pipe != -1)
			move_fd(prev_pipe, STDIN_FILENO);
		if (argv[end] && !strcmp(argv[end], "|"))
		{
			xclose(pipe_fd[0]);
			move_fd(pipe_fd[1], STDOUT_FILENO);
		}
		exec_cmd(argv, start, end, env);
	}
	if (prev_pipe != -1)
		xclose(prev_pipe);
	if (is_pipe(argv[end]))
		xclose(pipe_fd[1]);
	waitpid(pid, NULL, 0);
	if (argv[end] == NULL)
		return (0);
	return (run_cmds(argv, env, end + 1, is_pipe(argv[end]) ? pipe_fd[0] : -1));
}

int main(int argc, char **argv, char **env)
{
	if (argc < 2)
		return (0);
	else if (strcmp(argv[1], "cd") == 0)
		builtin_cd(argc, argv);
	return (run_cmds(argv, env, 1, -1));
}
```