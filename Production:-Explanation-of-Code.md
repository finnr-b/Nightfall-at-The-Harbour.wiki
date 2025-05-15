Nightfall at the Harbour features a functioning main menu, pause menu, health system, player movement with crouching, and firing and reloading a pistol. This page will serve as an explanation for the scripts which I have written:

# The Menus: # 

## Main Menu: ## 

With this script, the player can do three things. The player can: 

* Start the game

* Look at the controls

* Quit the game

The player will see this main menu as soon as the game opens. Here's how the script looks:

      using System.Collections;
      using System.Collections.Generic;
      using UnityEngine;
      using UnityEngine.SceneManagement;

      public class MainMenu : MonoBehaviour
      {
        // It's time to play the game.
        public void StartGame()
        {
            SceneManager.LoadScene("MainGame");
        }

        // Let's tweak some stuff.
        public void GoToSettingsMenu()
        {
            SceneManager.LoadScene("SettingsMenu");
        }

        // Time to play something else.
        public void QuitGame()
        {
            Application.Quit();
            Debug.Log("The application has quit.");
        }

        // Update is called once per frame
        void Update()
        {
            if (Input.GetKeyDown(KeyCode.Escape))
            {
                Application.Quit();
                Debug.Log("The application has quit.");
            }
        }
      }