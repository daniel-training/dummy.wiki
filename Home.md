Welcome to the dummy wiki!

```mermaid

classDiagram
   direction RL
    Room "*" -- "1" User
    Room "1" -- "*" Message
    Message "*" -- "1" User
  

    class Room{
        -long id 
        -String uuid 
        -String title
        -String description    
        -User owner
        -Instant createdAt 
        -Instant updatedAt  
        -List<Message> messages
    }
    class User{
        -long id 
        -String uuid   
        -Role role  
        -String name
        -String surname
        -String nickname
        -String email   
        -boolean active
        -Instant createdAt 
        -Instant updatedAt
        -List<Room> rooms
        -List<Message> messages        

    }
    class Message{
        -long id 
        -String uuid 
        -User user
        -Room room
        -String content   
        -Instant createdAt        
    }

```