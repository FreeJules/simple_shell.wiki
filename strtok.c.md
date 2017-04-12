This page explains the strtok function that our shell uses.

```C
#include "shell.h"
/**
 * count_words - counts separate words in string
 * @str: pointer to s
 * @delim: delimiter
 * Return: number of words
 */
int count_words(char *str, char delim)
{
	int i, count;

	i = 0;
	count = 0;
	while (str[i] != '\0')
	{
		if (str[i] != delim && (str[i + 1] == delim || str[i + 1] == '\0'))
			count++;
		i++;
	}
	return (count);
}
```
---
```C
/**
 * _wrdlen - returns the lenght of a word
 * @s: pointer to s
 * @delim: delimiter
 * Return: 0 on success
 */
int _wrdlen(char *s, char delim)
{
	int count = 0;

	while (*(s + count) != delim && *(s + count) != '\0')
		count++;
	return (count);
}
```
---
```C
/**
 * strtow - splits a string into words
 * @str: string to break
 * @delim: delimiter
 * Return: array of strings(words)
 */
char **strtow(char *str, char delim)
{
	int i, j, k, h, c, len;
	char **words;

/*if string is NULL return NULL */
	if (str == NULL || str[0] == '\0')
		return (NULL);
/*runs count_words function to return number of words in string */
	c = count_words(str, delim);
/*if count is 0, return NULL*/
	if (c == 0)
		return (NULL);
	/*allocate memory for pointers */
	/*use c + 1 to account for NULL pointer at end of array */
	words = malloc(sizeof(char *) * (c + 1));
	if (words == NULL)
		return (NULL);
	i = 0; /* counts through entire string */
	j = 0; /* counts through each word in string */
	while (str[i] != '\0')
	{
		while (str[i] == delim && str[i] != '\0')
			i++;
		if (str[i] == '\0')
		{
			words[j] = NULL;
			return (words);
		}
		/* allocate memory for words in string */
		/* str + i is a pointer to null character */
		words[j] = malloc(sizeof(char) * _wrdlen(str + i, delim) + 1);
		if (words[j] == NULL)
		{
			for (k = j - 1; k >= 0; k--)
				free(words[k]);
			free(words);
			return (NULL);
		}
		len = _wrdlen(str + i, delim);
		for (h = 0; h < len && str[i] != '\0'; h++, i++)
			words[j][h] = str[i];
		words[j][h] = '\0';
		j++;
	}
	words[j] = NULL;
	return (words);
}
```