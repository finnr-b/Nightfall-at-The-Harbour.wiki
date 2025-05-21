# The Enemy: # 

## The Three States Script: ## 

This script allows for the enemy to patrol the area, chase after and attack the player.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.AI;

    public class EnemyAI : MonoBehaviour
    {
       public NavMeshAgent agent;
       public Transform player;
       public LayerMask whatIsGround, whatIsPlayer;

    // The AI Patrols...

    public Vector3 walkPoint;
    bool walkPointSet;
    public float walkPointRange;

    // The AI Attacks!!!

    public float timeBetweenAttacks;
    bool alreadyAttacked;
    private EnemyGunController gunController;

    // Swapping the States

    public float sightRange, attackRange;
    public bool playerInSightRange, playerInAttackRange;

    private void Awake()
    {
        player = GameObject.Find("Player").transform;
        agent = GetComponent<NavMeshAgent>();
        gunController = GetComponentInChildren<EnemyGunController>();
    }

    // Update is called once per frame
    private void Update()
    {
        playerInSightRange = Physics.CheckSphere(transform.position, sightRange, whatIsPlayer);
        playerInAttackRange = Physics.CheckSphere(transform.position, attackRange, whatIsPlayer);

        if (!playerInSightRange && !playerInAttackRange) Patrolling();
        if (playerInSightRange && !playerInAttackRange) ChasePlayer();
        if (playerInSightRange && playerInAttackRange) AttackPlayer();
    }

    private void Patrolling()
    {
        if (!walkPointSet) SearchWalkPoint();

        if (walkPointSet)
            agent.SetDestination(walkPoint);

        Vector3 distanceToWalkPoint = transform.position - walkPoint;

        // The AI reached the Walkpoint YIPPIEEEEEEEEE!!!!
        if (distanceToWalkPoint.magnitude < 1f)
            walkPointSet = false;
    }

    private void SearchWalkPoint()
    {
        // This part calculates a random point in the range.
        float randomZ = Random.Range(-walkPointRange, walkPointRange);
        float randomX = Random.Range(-walkPointRange, walkPointRange);

        walkPoint = new Vector3(transform.position.x + randomX, transform.position.y, transform.position.z + randomZ);

        // This part makes sure the enemy does not wander out of bounds.
        if (Physics.Raycast(walkPoint, -transform.up, 2f, whatIsGround))
            walkPointSet = true;
    }

    private void ChasePlayer()
    {
        agent.SetDestination(player.position);
    }

    private void AttackPlayer()
    {
        // This part makes sure the enemy doesn't move for difficulty sake
        agent.SetDestination(transform.position);

        transform.LookAt(player);

        if (!alreadyAttacked)
        {
            if (gunController != null)
            {
                gunController.Shoot();

                alreadyAttacked = true;
                Invoke(nameof(ResetAttack), timeBetweenAttacks);
            }
        }
    }

    private void ResetAttack()
    {
        alreadyAttacked = false;
    }
}

## The Enemy's Weapon: ## 

This script allows for the enemy to fire at the player. The bullet from their gun would damage the player for a set amount of health.

    using UnityEngine;

    public class EnemyGunController : MonoBehaviour
    {
        public GameObject bulletPrefab;
        public Transform firePoint;

    public float bulletForce = 20f;
    public float bulletDamage = 10f;

    public void Shoot()
    {
        GameObject enemyBullet = Instantiate(bulletPrefab, firePoint.position, firePoint.rotation);

        BulletDamage bulletScript = enemyBullet.GetComponent<BulletDamage>();
        if (bulletScript != null)
        {
            bulletScript.SetShooter(transform.root.gameObject);
            bulletScript.damage = this.bulletDamage;
        }

        // Add force to the bullet
        Rigidbody rb = enemyBullet.GetComponent<Rigidbody>();
        if (rb != null)
        {
            rb.AddForce(firePoint.forward * bulletForce, ForceMode.VelocityChange);
        }

    }

}

## The Enemy's Health: ## 

This script contains the health for the enemy. When they die, the capsule representing their body and their gun despawns.

    using UnityEngine;

    public class Target : MonoBehaviour
    {
        public float health = 100f;

    public void TakeDamage(float amount)
    {
        health -= amount;
        Debug.Log(gameObject.name + " took " + amount + " damage. Current Health: " + health); // Feedback
        if (health <= 0f)
        {
            Die();
        }
    }

    void Die()
    {
        Debug.Log(gameObject.name + " has died L bozo");
        EnemyGunController gun = GetComponent<EnemyGunController>();
        if (gun != null) gun.enabled = false;

        Destroy(gameObject, 0.1f); // Slight delay to make sure the damage is registered
    }

}

# The Player's Gun: #

## Firing the Gun

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using TMPro;
using Unity.VisualScripting;
using JetBrains.Annotations;

public class ProjectileGun : MonoBehaviour
{
    public GameObject bullet;
    public float shootForce;

    // Some Gun Stats
    public float timeBetweenShooting, spread, reloadTime, timeBetweenShots;
    public int magazineSize, bulletsPerTap;
    public bool allowButtonHold;

    int bulletsLeft, bulletsShot;

    // Recoil
    public Rigidbody playerRb;
    public float recoilForce;

    // Some more bools
    bool shooting, readyToShoot, reloading;

    // References
    public Camera fpsCam;
    public Transform attackPoint;

    //Graphics
    public GameObject muzzleFlash;
    public TextMeshProUGUI ammunitionDisplay;

    // Some bug fixing
    public bool allowInvoke = true;
    public float muzzleFlashDuration = 0.1f;

    private void Awake()
    {
        // This will make sure the magazine is full
        bulletsLeft = magazineSize;
        readyToShoot = true;
    }
    // Update is called once per frame
    private void Update()
    {
        MyInput();

        // Set the ammo display, if it exists
        if (ammunitionDisplay != null)
            ammunitionDisplay.SetText(bulletsLeft / bulletsPerTap + " / " + magazineSize / bulletsPerTap);
    }
    private void MyInput()
    {
        // This checks if the player is allowed to hold down the button and take the input
        if (allowButtonHold)
            shooting = Input.GetMouseButton(0);
        else
            shooting = Input.GetMouseButtonDown(0);

        // The player reloads
        if (Input.GetKeyDown(KeyCode.R) && bulletsLeft < magazineSize && !reloading) Reload();
        if (readyToShoot && shooting && !reloading && bulletsLeft <= 0) Reload();

        // The player shoots
        if (readyToShoot && shooting && !reloading && bulletsLeft > 0)
            if (!PauseMenu.isPaused)
        {
            // This sets the bullets shot to 0
            bulletsShot = 0;

            Shoot();
        }
    }

    private void Shoot()
    {
        readyToShoot = false;

        // This part will find the exact hit position of my bullet using a raycast
        Ray ray = fpsCam.ViewportPointToRay(new Vector3(0.5f, 0.5f, 0));
        RaycastHit hit;

        //This will check if the ray has hit something
        Vector3 targetPoint;
        if (Physics.Raycast(ray, out hit))
            targetPoint = hit.point;
        else
            targetPoint = ray.GetPoint(75); // This is just a point far away from the player

        // This part will calculate the direction from attackPoint to targetPoint
        Vector3 directionWithoutSpread = targetPoint - attackPoint.position;

        // Caluclating the spread
        float x = Random.Range(-spread, spread);
        float y = Random.Range(-spread, spread);

        // Calculating a new direction with spread
        Vector3 directionWithSpread = directionWithoutSpread + new Vector3(x, y, 0);

        //Instantiating the bullet whilst also making sure the bullet faces the shooting direction
        GameObject currentBullet = Instantiate(bullet, attackPoint.position, Quaternion.LookRotation(directionWithSpread.normalized)); // The bullets are stored here

        // Adding force to the bullet and ensuring the bullet has a rigidbody
        Rigidbody bulletRb = currentBullet.GetComponent<Rigidbody>();

        if (bulletRb != null)
        {
            bulletRb.AddForce(directionWithSpread.normalized * shootForce, ForceMode.Impulse);
        }

        // This part does three things: it instantiates the muzzle flash, parents it to the attackPoint at the barrel of the pistol, and ensures it doesn't repeat by setting a muzzleFlashDuration and destroying it when the duration is over.
        if (muzzleFlash != null)
        {
            GameObject flashInstance = Instantiate(muzzleFlash, attackPoint.position, attackPoint.rotation);
            flashInstance.transform.parent = attackPoint;
            Destroy(flashInstance, muzzleFlashDuration);
        }

        // Updating the ammo count
        bulletsLeft--;
        bulletsShot++;

        // Invoking the resetShot function (if it's not already been invoked)
        if (allowInvoke)
        {
            Invoke("ResetShot", timeBetweenShooting);
            allowInvoke = false;

            // This part adds recoil from the gun to the player
            playerRb.AddForce(-directionWithSpread.normalized * recoilForce, ForceMode.Impulse);
        }

        // If there's been more than one bulletsPerTap, this bit of code will make sure to repeat the shoot function
        if (bulletsShot < bulletsPerTap && bulletsLeft > 0)
            Invoke("Shoot", timeBetweenShots);
    }
    private void ResetShot()
    {
        readyToShoot = true;
        allowInvoke = true;
    }

    private void Reload()
    {
        reloading = true;
        Invoke("ReloadFinished", reloadTime);
        Debug.Log("The player is reloading, be patient..");
    }

    private void ReloadFinished()
    {
        bulletsLeft = magazineSize;
        reloading = false;
        Debug.Log("The player has finished reloading :D");
    }
}

## Bullet Damage: ## 

This script ensures that the bullet fired by the player damages the enemy and despawns the bullet if it doesn't hit anything after a certain amount of time.

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BulletDamage : MonoBehaviour
{
    public float damage = 25f;
    public float lifespan = 5f;

    // Since both the player and enemy are firing a gun, this will help keep track of who fired this bullet
    private GameObject shooter;

    public void SetShooter(GameObject shooterRef)
    {
        shooter = shooterRef;
    }

    void Awake()
    {
        Destroy(gameObject, lifespan);
    }

    void OnCollisionEnter(Collision collision)
    {
        if (shooter != null && collision.transform.root.gameObject == shooter.transform.root.gameObject)
        {
            return;
        }

        // Checking for damage for the player and enemy
        PlayerHealth playerHealth = collision.gameObject.GetComponent<PlayerHealth>();
        if (playerHealth != null)
        {
            Debug.Log("Bullet hit Player for " + damage + " damage, don't die!");
            playerHealth.TakeDamage(damage);
            DestroyBullet();
            return;
        }

        void DestroyBullet()
        {
            Destroy(gameObject);
        }

        Target target = collision.gameObject.GetComponent<Target>();
        if (target != null)
        {
            Debug.Log("Bullet hit Target " + target.name + " for " + damage + " damage, keep going!");
            target.TakeDamage(damage);
            DestroyBullet();
            return;
        }
    }
}