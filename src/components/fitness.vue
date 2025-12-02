<script >
 export default {
  name: 'ScheduleForm',
  data() {
    return {
   
      form: {
        name: '',
        coach: '',
        start: '',
        end: '',
        capacity: '',
        date:'',
      },
      
      sessions: [],
      
      error: "",
    };
  },
  computed: {
    
    totalSessions() {
      return this.sessions.length;
    },
  },
  methods: {
    submitForm() {
      this.error = '';

      if (
        !this.form.name ||
        !this.form.coach ||
        !this.form.start ||
        !this.form.end ||
        !this.form.date ||
        !this.form.capacity
      ) {
        this.error = "All fields are required.";
        return;
      }


      if (this.form.end <= this.form.start) {
        this.error = "End time must be later than start time.";
        return;
      }
      if (isNaN(this.form.capacity)) {
        this.error = "Capacity must be a number.";
        return;
      }
   
      this.sessions.push({
        id: Date.now(),
        name: this.form.name,
        coach: this.form.coach,
        date: this.form.date,
        start: this.form.start,
        end: this.form.end,
        capacity: Number(this.form.capacity),
      });

      this.form.name = "";
      this.form.coach = "";
      this.form.date = "";
      this.form.start = "";
      this.form.end = "";
      this.form.capacity = "";
    },
    deleteSession(id) {
      this.sessions = this.sessions.filter((s) => s.id !== id);
    },
  },
};
</script>

<template>

<div class="container">
    <div class="form_area">
        <p class="title">SIGN UP</p>
        <form @submit.prevent='submitForm'   action="">
            <div class="form_group">
                <label class="sub_title" for="name">Name</label>
                <input  v-model="form.name" placeholder="Enter your full name" class="form_style" type="text" >
            </div>

            <div class="form_group">
                <label class="sub_title" for="coach_name">Coach's Name</label>
                <input  v-model="form.coach" placeholder="Enter your Coach's name" class="form_style" type="text">
            </div>

             <div class="form_group">
                <label class="sub_title" for="date">date</label>
                <input  v-model="form.date" placeholder="Enter your Coach's name" class="form_style" type="date">
            </div>


         <div class="form_group">
           <label class="sub_title" for="start_time">Start Time</label>
            <input v-model="form.start" placeholder="Enter scheduled start time" id="start_time" class="form_style" type="time">
               </div>

            <div class="form_group">
            <label class="sub_title" for="end_time">End Time</label>
           <input v-model="form.end" placeholder="Enter scheduled end time" id="end_time" class="form_style" type="time">
           </div>

           <div class="form_group">
            <label class="sub_title" for="capacity">Capacity</label>
           <input v-model="form.capacity" placeholder="Capacity " id="capacity" class="form_style" type="capacity">
           </div>

            <p v-if='error' style='color:red ; font-weight:600;'>{{ error }}</p>
            <div>
                <button  class="btn" type="submit" >SUBMIT SCHEDULE</button>

                <p>Have an Account? <a class="link" href="">Login Here!</a></p><a class="link" href="">
            </a></div><a class="link" href="">
             <p class='empty' v-if='sessions.length === 0'    >No sessions available or Scheduled</p>
          </a>
        </form>
    </div>

<div class='schedule_list'>
    <div 
        class="session_card"
        v-for="session in sessions"
        :key="session.id"
      >
        <p><strong>{{ session.name }}</strong> (Coach: {{ session.coach }})</p>
        <p>Date: {{ session.date }}</p>
        <p>{{ session.start }} — {{ session.end }}</p>
        <p>Capacity: {{ session.capacity }}</p>
        <p>Total sessions:{{ totalSessions }}</p>
        <button class="delete_btn" @click="deleteSession(session.id)">
          Delete
        </button>
      </div>
</div>
</div>
</template>

<style>

.form_area {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  background-color: #EDDCD9;
  height: auto;
  width: auto;
  border: 2px solid #264143;
  border-radius: 20px;
  box-shadow: 3px 4px 0px 1px #E99F4C;
}

.title {
  color: #264143;
  font-weight: 900;
  font-size: 1.5em;
  margin-top: 20px;
}

.sub_title {
  font-weight: 600;
  margin: 5px 0;
}

.form_group {
  display: flex;
  flex-direction: column;
  align-items: baseline;
  margin: 10px;
}

.form_style {
  outline: none;
  border: 2px solid #264143;
  box-shadow: 3px 4px 0px 1px #E99F4C;
  width: 290px;
  padding: 12px 10px;
  border-radius: 4px;
  font-size: 15px;
}

.form_style:focus, .btn:focus {
  transform: translateY(4px);
  box-shadow: 1px 2px 0px 0px #E99F4C;
}

.btn {
  padding: 15px;
  margin: 25px 0px;
  width: 290px;
  font-size: 15px;
  background: #DE5499;
  border-radius: 10px;
  font-weight: 800;
  box-shadow: 3px 3px 0px 0px #E99F4C;
}

.btn:hover {
  opacity: .9;
}

.link {
  font-weight: 800;
  color: #264143;
  padding: 5px;
}
.container {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
@media (min-width: 768px) {
  .container {
    flex-direction: row;
    justify-content: space-between;
  }
}
.schedule_list {
  width: 100%;
}
.session_card {
  padding: 12px;
  background: #f4f4f4;
  margin-bottom: 10px;
  border-radius: 6px;
  color: #264143;
}
.delete_btn {
  background: #d73737;
  color: white;
  padding: 6px 12px;
  border: none;
  margin-top: 8px;
  border-radius: 4px;
}
.empty {
  color: gray;
  font-style: italic;
}

</style>