```js
{
    entities: {
        users:{
            1: {
                id: 1,
                username: "insert_username_here",
                email: "insert_email_here"
                }
            2: {
                id: 2,
                username: "another_one",
                email: "another_email"
                }
        },
        photos:{
            1: {
                id: 1,
                title: "insert_title_here",
                description: "descriptive_description",
                user_id: 1,
                group_id: 1,
                album_id: 1
                }
        },
        albums:{
            1: {
                id: 1,
                name: "album_name",
                description: "album_description",
            }
        },
        comments:{
            1: {
                id: 1,
                user_id: 1,
                photo_id: 1,
                comment: "henlo"
            }
        },
        faves:{
            1: {
                id: 1,
                user_id: 1
            }
        }
    }
}
```