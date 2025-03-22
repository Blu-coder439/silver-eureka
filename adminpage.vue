<template>
  <div class="admin-container">
    <aside class="sidebar" @mouseenter="isExpanded = true" @mouseleave="isExpanded = false">
      <div class="sidebar-header">
        <img class="circular--square" src="@/assets/images/img_avatar.png" alt="Admin Avatar" />
        <h2 v-if="isExpanded">Admin</h2>
      </div>
      <ul class="sidebar-links">
        <h4 v-if="isExpanded" class="section-title">Main menu</h4>
        <li v-for="item in menuItems" :key="item.text">
          <a :href="item.link">
            <span class="material-symbols-outlined" aria-hidden="true">{{ item.icon }}</span>
            <span v-if="isExpanded" class="text">{{ item.text }}</span>
          </a>
        </li>
        
        <h4 v-if="isExpanded" class="section-title">General</h4>
        <li v-for="item in generalItems" :key="item.text">
          <a :href="item.link">
            <span class="material-symbols-outlined" aria-hidden="true">{{ item.icon }}</span>
            <span v-if="isExpanded" class="text">{{ item.text }}</span>
          </a>
        </li>

        <h4 v-if="isExpanded" class="section-title">Accounts</h4>
        <li v-for="item in accountItems" :key="item.text">
          <a :href="item.link">
            <span class="material-symbols-outlined" aria-hidden="true">{{ item.icon }}</span>
            <span v-if="isExpanded" class="text">{{ item.text }}</span>
          </a>
        </li>
      </ul>
    </aside>
  </div>
</template>

<script>
export default {
  name: "AdminPage",
  name: "dashboard",
  data() {
    return {
      isExpanded: false,
      menuItems: [
        { text: "Dashboard", icon: "dashboard", link: "dashboard" },
        { text: "Overview", icon: "visibility", link: "overview.html" },
        { text: "Charts", icon: "monitoring", link: "#" }
      ],
      generalItems: [
        { text: "Projects", icon: "folder", link: "#" },
        { text: "Transfer", icon: "swap_horiz", link: "#" },
        { text: "Reports", icon: "flag", link: "notifications.html" },
        { text: "Client Announcements", icon: "campaign", link: "clientannouncements.html" },
        { text: "Code Repository", icon: "code", link: "#" },
        { text: "Subscription Packages", icon: "subscriptions", link: "#" },
        { text: "Bench Portal", icon: "folder", link: "#" },
        { text: "Sites", icon: "folder", link: "#" },
        { text: "Bench Apps", icon: "folder", link: "#" }
      ],
      accountItems: [
        { text: "Profile", icon: "person", link: "#" },
        { text: "Settings", icon: "settings", link: "#" },
        { text: "Logout", icon: "logout", link: "#" }
      ]
    };
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined&display=swap');
@import url('https://fonts.cdnfonts.com/css/league-spartan');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'League Spartan', sans-serif;
}

.admin-container {
  display: flex;
  background-color: white;
  height: 100vh;
}

.sidebar {
    position: fixed;
    top: 0;
    left: 0;
    width: 85px;
    height: 100%;
    background-color: #7ebd9c;
    padding: 25px 10px;
    transition: width 0.4s ease;
    display: flex;
    flex-direction: column;
    overflow-x: hidden;
    white-space: nowrap;
    scrollbar-width: none; /* Firefox */
}

.sidebar::-webkit-scrollbar {
  display: none; /* Chrome, Safari, Opera */
}
.sidebar:hover {
  width: 260px;
}

.sidebar-header {
  display: flex;
  align-items: center;
  color: white;
  padding-left: 10px;
  font-size: 22px;
  font-weight: bold;
}

.sidebar-header img {
  width: 42px;
  border-radius: 50%;
  margin-right: 10px;
}

.sidebar-links {
  list-style: none;
  margin-top: 20px;
}

.section-title {
  margin-top: 15px;
  padding-top: 10px;
  border-top: 1px solid rgba(255, 255, 255, 0.5);
}

.sidebar-links li a {
  display: flex;
  align-items: center;
  padding: 12px 10px;
  text-decoration: none;
  color: white;
  transition: background 0.3s ease;
  gap: 10px;
  border-radius: 5px;
}

.sidebar-links a:hover {
  background-color: rgba(0, 0, 0, 0.1);
}

.material-symbols-outlined {
  font-size: 24px;
  text-align: center;
    min-width: 50px;
  font-family: 'Material Symbols Outlined', sans-serif;
}

.text {
  opacity: 0;
  transition: opacity 0.3s ease;
}

.sidebar:hover .text {
  opacity: 1;
}
</style>