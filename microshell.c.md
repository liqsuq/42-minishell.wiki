\# "error: fatal\n"はそこまで真剣に見てないかも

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

static int xdup(int fd)
{
	int newfd = dup(fd);

	if (newfd < 0)
		fatal_error();
	return (newfd);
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

static void xwait(void)
{
	if (waitpid(-1, NULL, 0) < 0)
		fatal_error();
}

static void builtin_cd(char **argv, int start, int end)
{
	if (end - start != 2)
		ft_putstr_fd("error: cd: bad arguments\n", 2);
	else if (chdir(argv[start + 1]) < 0)
	{
		ft_putstr_fd("error: cd: cannot change directory to ", 2);
		ft_putstr_fd(argv[start + 1], 2);
		ft_putstr_fd("\n", 2);
	}
}

static int	execute_command(char **argv, int start, int end, char **env)
{
	argv[end] = NULL;
	if (argv[start] && execve(argv[start], &argv[start], env) < 0)
	{
		ft_putstr_fd("error: cannot execute ", 2);
		ft_putstr_fd(argv[start], 2);
		ft_putstr_fd("\n", 2);
	}
	exit(1);
}

int main(int argc, char **argv, char **env)
{
	int pipefd[2];

	int tmpfd = xdup(STDIN_FILENO);
	int i = 1;
	while (i < argc)
	{
		int j = i;
		while (argv[j] && strcmp(argv[j], "|") && strcmp(argv[j], ";"))
			j++;
		if (argv[i] && strcmp(argv[i], "cd") == 0)
			builtin_cd(argv, i, j);
		else if (argv[j] && strcmp(argv[j], "|") == 0)
		{
			xpipe(pipefd);
			if (xfork() == 0)
			{
				xclose(pipefd[0]);
				xdup2(pipefd[1], STDOUT_FILENO);
				xclose(pipefd[1]);
				execute_command(argv, i, j, env);
			}
			xclose(pipefd[1]);
			xdup2(pipefd[0], STDIN_FILENO);
			xclose(pipefd[0]);
			xwait();
		}
		else
		{
			if (xfork() == 0)
				execute_command(argv, i, j, env);
			xdup2(tmpfd, STDIN_FILENO);
			xwait();
		}
		i = j + 1;
	}
	xclose(tmpfd);
	return (0);
}
```