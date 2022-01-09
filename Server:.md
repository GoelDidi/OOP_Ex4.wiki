## Button:
- #### draw: Call this method to draw the button on the screen.
- #### is_over(self, pos): Pos is the mouse position or a tuple of (x,y) coordinates.
## Client:
- #### start_connection: use with ip='127.0.0.1' , port=6666 to start a new connection to the game server.
- #### __send_message: send the message.
- #### get_agents: returns - json str of agents.
- #### add_agent:  param json_of_node should be in this format: '{"id":0}' (replace 0 with the desired starting node for the agent.) returns 'true' (as str) iff the agent has been added succesfuly
- #### get_graph: returns the graph as json str.
- #### get_info:  returns the current game info.
- #### get_pokemons: returns the current pokemons state as json str.
- #### is_running: returns 'true' (as str) if the game is still running, else: returns 'false' (also str).
- #### time_to_end: returns time to end in mili-seconds str.
- #### start: use start to run the game.
- #### stop: use stop to end the game and upload results.
- #### move: activate all valid choose_next_edge calls.
- #### choose_next_edge: choosing the next destination for a specific agent.
- #### log_in: enter your id as str to login and upload your score to the web server.
- #### stop_connection: use it to close the connection.

## student_code:
- #### scale: get the scaled data with proportions min_data, max_data relative to min and max screen dimensions.
- #### my_scale: decorate scale with the correct values.
- #### calculate_pokemons_location: Calculates the location of the pokemon.
- #### calculate_juiciness: This function returns the value of the pokemon, basically its a part of the algo that the max value is the most worthy pokemon that this agent should get we get the value by calculating the distance/speed so we could know the time it takes to get to the pokemon and then we add the weight of the edges to get to him sum it up in the total_time and then deduct it from the value of the pokemon.
- #### get_pokemon_src_and_dest_from_points: The pokemons that we get from the server don't have a src and dest, so we will do it between 2 nodes.
- #### is_pokemon_on_the_edge_of_2_points: checks if the pokemon is between two nodes, we do that by checking if the pos of the pokemon is on the Straight Equation between 2 nodes.
- #### move_agent: decide the next node that the agent will go to.
- #### add_agent: adds the agents from the server.
- #### pokemon_is_being_caught: checks if the pokemon has an agent assigned that is coming to catch him.