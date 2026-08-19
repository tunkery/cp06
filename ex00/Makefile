SRCS = main.cpp ScalarConverter.cpp

OBJS = $(SRCS:.cpp=.o)
NAME = buro
CC = c++
CFLAGS = -Wall -Werror -Wextra -std=c++17
RM = rm -f

all: $(NAME)

$(NAME): $(OBJS)
	$(CC) $(CFLAGS) $(OBJS) -o $(NAME)

%.o: %.cpp ScalarConverter.hpp
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	$(RM) $(OBJS)

fclean: clean
	$(RM) $(NAME)

re: fclean all

.PHONY: all clean fclean re