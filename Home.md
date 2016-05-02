@GET
    @Path("/{userid}/groups/adminedgroups")
    @Produces(MediaType.APPLICATION_XML)
    public Response getUserAdminedGroups(@PathParam("userid") int userid, @Context HttpHeaders headers) {

        if (userdao.getUsers().containsKey(userid)) {
            if (headers.getRequestHeaders().keySet().contains("authorization")) {
                String authCredentials = headers.getRequestHeader("authorization").get(0);
                boolean authResult = userdao.authenticateUser(authCredentials);
                int myID = userdao.getUserByName(userdao.decodeUsername(authCredentials)).getUserID();
                if (authResult && myID == userid) {
                    /*
                    Iterating through the group HashMap and adding all its values to an ArrayList because the 
                    @Produces annotation does not support maps
                     */
                    ArrayList returnarray = new ArrayList<Group>();
                    for (Map.Entry<Integer, Group> entry : userdao.getUser(userid).getGrouplist().entrySet()) {
                        if(entry.getValue().getGroupAdmins().containsKey(myID)){
                            returnarray.add(entry.getValue());
                        }
                    }
                    //Making the returnarray a generic entity so that it can be passed to client with the http response

                    GenericEntity<List<Group>> entity = new GenericEntity<List<Group>>(returnarray) {
                    };

                    return Response.status(200).entity(entity).build();

                } else {
                    return Response.status(401).entity("Authorization failed.").build();
                }
            } else {
                return Response.status(401).entity("Authorization failed.").build();
            }
        } else {
            return Response.status(404).entity("User not found").build();
        }
    }