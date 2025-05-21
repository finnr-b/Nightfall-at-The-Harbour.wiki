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

    public class PauseMenu : MonoBehaviour
    {
	public GameObject pauseMenu;
	public GameObject ammoCount;
	public GameObject playerHealth;
	public static bool isPaused;

	// Start is called before the first frame update
	void Start()
	{
		pauseMenu.SetActive(false);
		ammoCount.SetActive(true);
		playerHealth.SetActive(true);
	}

	// Update is called once per frame
	void Update()
	{
		if (Input.GetKeyDown(KeyCode.Escape))
		{
			if (isPaused)
			{
				ResumeGame();
			}
			else
			{
				PauseGame();
			}
		}
	}

	// Hold on a minute.
	public void PauseGame()
	{
		pauseMenu.SetActive(true);
		ammoCount.SetActive(false);
		playerHealth.SetActive(false);
		Time.timeScale = 0f;
		isPaused = true;
        Cursor.visible = true;
        Cursor.lockState = CursorLockMode.None;
    }

	// Ok, back to it.
	public void ResumeGame()
	{
		pauseMenu.SetActive(false);
		ammoCount.SetActive(true);
		playerHealth.SetActive(true);
		Time.timeScale = 1f;
		isPaused = false;
        Cursor.visible = false;
        Cursor.lockState = CursorLockMode.Locked;
    }

	// Let me try that differently
	public void RestartLevel()
             {
		Time.timeScale = 1f;
		SceneManager.LoadScene("MainGame");
             }
	// Ragequit
	public void GoToMainMenu()
	     {
		Time.timeScale = 1f;
		SceneManager.LoadScene("StartMenu");
	     }

	// Ragequit 2
	public void QuitGame()
	     {
		Application.Quit();
		Debug.Log("The application has quit.");
	     }
    }

## Pause Menu: ## 

The pause menu I have created can be activated by pressing Esc on the keyboard. In the menu, the player can:

* Restart the level

* Go back to Main Menu

* Quit the game

Here's how the script looks:

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement;

    public class PauseMenu : MonoBehaviour
    {
	public GameObject pauseMenu;
	public GameObject ammoCount;
	public GameObject playerHealth;
	public static bool isPaused;

	// Start is called before the first frame update
	void Start()
	{
		pauseMenu.SetActive(false);
		ammoCount.SetActive(true);
		playerHealth.SetActive(true);
	}

	// Update is called once per frame
	void Update()
	{
		if (Input.GetKeyDown(KeyCode.Escape))
		{
			if (isPaused)
			{
				ResumeGame();
			}
			else
			{
				PauseGame();
			}
		}
	}

	// Hold on a minute.
	public void PauseGame()
	{
		pauseMenu.SetActive(true);
		ammoCount.SetActive(false);
		playerHealth.SetActive(false);
		Time.timeScale = 0f;
		isPaused = true;
        Cursor.visible = true;
        Cursor.lockState = CursorLockMode.None;
    }

	// Ok, back to it.
	public void ResumeGame()
	{
		pauseMenu.SetActive(false);
		ammoCount.SetActive(true);
		playerHealth.SetActive(true);
		Time.timeScale = 1f;
		isPaused = false;
        Cursor.visible = false;
        Cursor.lockState = CursorLockMode.Locked;
    }

	// Let me try that differently
	public void RestartLevel()
    {
		Time.timeScale = 1f;
		SceneManager.LoadScene("MainGame");
    }
	// Ragequit
	public void GoToMainMenu()
	{
		Time.timeScale = 1f;
		SceneManager.LoadScene("StartMenu");
	}

	// Ragequit 2
	public void QuitGame()
	{
		Application.Quit();
		Debug.Log("The application has quit.");
	}
    }

## Controls Menu: ## 

This script is short and simple. It's a menu that lets the player look at the controls and head back to the main menu:

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement;

    public class ControlsMenu : MonoBehaviour
    {
       public void GoToMainMenu()
        {
          SceneManager.LoadScene("StartMenu");
        }

    }


## Game Over Screen: ##

This screen pops up when the player dies. It gives the player the options of:

* Restarting the level

* Going back to Main Menu

* Quitting the game

     using System.Collections;
     using System.Collections.Generic;
     using UnityEngine;
     using UnityEngine.SceneManagement;

     public class GameOverScreen : MonoBehaviour
     {
        private void OnEnable()
        {
             Cursor.visible = true;
             Cursor.lockState = CursorLockMode.None;
        }

        // Let's try that again.
        public void RestartingGame()
        {
             SceneManager.LoadScene("MainGame");
             Debug.Log("Player has restarted the level.");
        }

        // I give up.
        public void GoToMainMenu()
        {
             SceneManager.LoadScene("StartMenu");
             Debug.Log("Player has gone back to main menu.");
        }

        // No really, I give up.
        public void QuitGame()
        {
            Application.Quit();
            Debug.Log("The application has quit.");
        }
     }

(For some reason, this script isn't displaying properly on this page. If you would like a proper look, please click [this link](https://github.com/finnr-b/Nightfall-at-The-Harbour/blob/main/Assets/Scripts/Menus%20%26%20Other%20Screens/GameOverScreen.cs).)

# Gameplay: # 

## Player: ## 

### Crouching: ###

This script, coupled with the player's movement, is a good combination of full control over actions that can be achieved in the game. When crouched, the player's height and movement speed decrease.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class Crouch : MonoBehaviour
    {
    public CharacterController PlayerController;
    public float crouchSpeed, normalHeight, crouchHeight;
    public Vector3 offset;
    public Transform player;
    bool crouching;

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.C))
        {
            crouching = !crouching;
        }

        if (crouching == true)
        {
            PlayerController.height = PlayerController.height - crouchSpeed * Time.deltaTime;
            if(PlayerController.height <= crouchHeight)
            {
                PlayerController.height = crouchHeight;
            }
        }

        if (crouching == false)
        {
            PlayerController.height = PlayerController.height + crouchSpeed * Time.deltaTime;
            if (PlayerController.height < normalHeight)
            {
                player.gameObject.SetActive(false);
                player.position = player.position + offset * Time.deltaTime;
                player.gameObject.SetActive(true);
            }

            if (PlayerController.height >= normalHeight)
            {
                PlayerController.height = normalHeight;
            }
        }
    }
}

### Health System: ###

With this health system, the character's health is properly and accurately displayed at the screen's bottom left corner. When the health reaches zero, the player is sent to the game over screen.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.UI;
    using UnityEngine.SceneManagement;
    using TMPro;

    public class PlayerHealth : MonoBehaviour
    {
        public float maxHealth = 100f;
        public float currentHealth;

        public TextMeshProUGUI healthTextDisplay;

    public float debugDamageAmount = 10f;
    public KeyCode debugDamageKey = KeyCode.F;

    void Start()
    {
        currentHealth = maxHealth;
        UpdateHealthUI(); // Initialize health bar
    }

    // Update is called once per frame
    private void Update()
    {
        if (Input.GetKeyDown(debugDamageKey))
        {
            TakeDamage(debugDamageAmount);
        }
    }

    public void TakeDamage(float amount)
    {
        currentHealth -= amount;
        currentHealth = Mathf.Clamp(currentHealth, 0, maxHealth); // This makes sure the health doesn't go below 0 or above max

        Debug.Log("Player took " + amount + " damage. Current Health: " + currentHealth);
        UpdateHealthUI();

        if (currentHealth <= 0f)
        {
            Die();
        }
    }

    void UpdateHealthUI()
    {
        if (healthTextDisplay != null)
        {
            healthTextDisplay.text = "HP: " + Mathf.RoundToInt(currentHealth).ToString() + " / " + Mathf.RoundToInt(maxHealth).ToString();
        }
    }

    // Take the L
    void Die()
    {
        Debug.Log("You died :(");
        SceneManager.LoadScene("GameOver");
    }
}