**These features are coming soon**

A single zero cost and immobile Team Base Station can be deployed along with your robots. You may find the Team Base Station useful for robot coordination, reporting artifacts, and logging.

# Local development

A Team Base Station is specified on the command line using `robotNameN:=teambase robotConfigN:=teambase`. For example, if you want your first robot to be a Team Base Station then you could launch the `simple_cave_01` world using:

```
ign launch cave_circuit.ign worldName:=simple_cave_01 robotName1:=teambase robotConfig1:=teambase
```

# Cloudsim deployment via REST call

You can deploy a simulation on Cloudsim with a Team Base Station by adding `-F robot_name="teambase" -F robot_type="teambase"`. For example,you could submit to the Cave Qualification with a Team Base Station using:

```
curl -k -X POST --url https://cloudsim.ignitionrobotics.org/1.0/simulations -F name="MyUrbanQualSubmission" -F owner="OSRF SubT RedTeam" -F circuit="Cave Qualification" -F robot_name="teambase" -F robot_type="teambase" -F robot_image="YOUR_TEAMBASE_IMAGE" --header "Private-Token: YOUR_ACCESS_TOKEN"
```

[Click here](https://github.com/osrf/subt/wiki/Cloudsim%20Submission#rest-interface-submission) for more information on using the [REST interface](https://github.com/osrf/subt/wiki/Cloudsim%20Submission#rest-interface-submission).
 
# Cloudsim deployment via the SubT Portal

You can deploy a simulation on Cloudsim with a Team Base Station by adding the Docker Image URL into the text field labeled "Team Base Station Docker Image URL". If this optional text field is filled, the simulation instance will include a Team Base Station with the name `teambase`. If the URL is left blank, no Team Base Station will be instantiated in the submission.