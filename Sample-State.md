    {
      entities:{
        users:{1:{id:1, username:'', city:'', country:'', thumbnail_url:'', banner_url:'', firstname:'', 
              lastname:''},...}, 
        tracks:{1:{id:1, title:'', song:'', art_url:'', artist_id:''}...},
        comments:{1:{id:1, body:'', author_id:'', track_id:''},
        lists:{1:{}...}
      },
      UI:{
        song_playing: true/false,
        current_song: :songId,
        song_queue: [:songId, :songId, ...]
        current_timestamp: html 
      },
      errors:{
        login_form_error:{},
        track_form_error:{},
        profile_form_error:{},
        signup_form_error:{}
      },
      session:{
        current_user:{:userId, :username}
      }
    }