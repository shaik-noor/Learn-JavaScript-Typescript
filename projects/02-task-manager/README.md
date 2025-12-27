# ✅ Project 2: Type-Safe Task Manager

> Build a task management app using TypeScript with interfaces, generics, and classes!

---

## 🎯 What You'll Build

A command-line task manager that:
- Create, read, update, delete tasks
- Filter tasks by status
- Uses interfaces for type safety
- Implements generics for a reusable storage system
- Uses classes for task management

---

## 📚 Skills Practiced

- TypeScript interfaces
- Type aliases
- Generics
- Classes with access modifiers
- Utility types
- Module organization

---

## 📁 Project Structure

```
02-task-manager/
├── src/
│   ├── index.ts
│   ├── types.ts
│   ├── Task.ts
│   ├── TaskManager.ts
│   └── Storage.ts
├── dist/
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🚀 Getting Started

### Step 1: Initialize Project

```bash
mkdir task-manager
cd task-manager
npm init -y
npm install -D typescript ts-node @types/node
npx tsc --init
```

Update `tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}
```

Add scripts to `package.json`:
```json
"scripts": {
  "dev": "ts-node src/index.ts",
  "build": "tsc",
  "start": "node dist/index.js"
}
```

---

### Step 2: Define Types (src/types.ts)

```typescript
// Task status
export type TaskStatus = 'pending' | 'in-progress' | 'completed';

// Task priority
export type TaskPriority = 'low' | 'medium' | 'high';

// Base entity with ID
export interface Entity {
    id: string;
    createdAt: Date;
    updatedAt: Date;
}

// Task interface
export interface Task extends Entity {
    title: string;
    description?: string;
    status: TaskStatus;
    priority: TaskPriority;
    dueDate?: Date;
    tags: string[];
}

// Task creation input (without auto-generated fields)
export type CreateTaskInput = Pick<Task, 'title' | 'priority'> & 
    Partial<Pick<Task, 'description' | 'dueDate' | 'tags'>>;

// Task update input
export type UpdateTaskInput = Partial<Omit<Task, 'id' | 'createdAt'>>;

// Filter options
export interface TaskFilters {
    status?: TaskStatus;
    priority?: TaskPriority;
    tag?: string;
}
```

---

### Step 3: Create Generic Storage (src/Storage.ts)

```typescript
import { Entity } from './types';

// Generic storage interface
export interface IStorage<T extends Entity> {
    getAll(): T[];
    getById(id: string): T | undefined;
    add(item: T): T;
    update(id: string, updates: Partial<T>): T | undefined;
    delete(id: string): boolean;
    filter(predicate: (item: T) => boolean): T[];
}

// In-memory storage implementation
export class MemoryStorage<T extends Entity> implements IStorage<T> {
    private items: Map<string, T> = new Map();
    
    getAll(): T[] {
        return Array.from(this.items.values());
    }
    
    getById(id: string): T | undefined {
        return this.items.get(id);
    }
    
    add(item: T): T {
        this.items.set(item.id, item);
        return item;
    }
    
    update(id: string, updates: Partial<T>): T | undefined {
        const item = this.items.get(id);
        if (!item) return undefined;
        
        const updatedItem = {
            ...item,
            ...updates,
            updatedAt: new Date()
        };
        
        this.items.set(id, updatedItem);
        return updatedItem;
    }
    
    delete(id: string): boolean {
        return this.items.delete(id);
    }
    
    filter(predicate: (item: T) => boolean): T[] {
        return this.getAll().filter(predicate);
    }
}
```

---

### Step 4: Create Task Class (src/Task.ts)

```typescript
import { Task as ITask, TaskStatus, TaskPriority, CreateTaskInput } from './types';

export class Task implements ITask {
    public readonly id: string;
    public title: string;
    public description?: string;
    public status: TaskStatus;
    public priority: TaskPriority;
    public dueDate?: Date;
    public tags: string[];
    public readonly createdAt: Date;
    public updatedAt: Date;
    
    constructor(input: CreateTaskInput) {
        this.id = this.generateId();
        this.title = input.title;
        this.description = input.description;
        this.status = 'pending';
        this.priority = input.priority;
        this.dueDate = input.dueDate;
        this.tags = input.tags ?? [];
        this.createdAt = new Date();
        this.updatedAt = new Date();
    }
    
    private generateId(): string {
        return `task_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
    }
    
    // Status management methods
    start(): void {
        if (this.status === 'pending') {
            this.status = 'in-progress';
            this.updatedAt = new Date();
        }
    }
    
    complete(): void {
        this.status = 'completed';
        this.updatedAt = new Date();
    }
    
    reopen(): void {
        this.status = 'pending';
        this.updatedAt = new Date();
    }
    
    // Tag management
    addTag(tag: string): void {
        if (!this.tags.includes(tag)) {
            this.tags.push(tag);
            this.updatedAt = new Date();
        }
    }
    
    removeTag(tag: string): void {
        const index = this.tags.indexOf(tag);
        if (index > -1) {
            this.tags.splice(index, 1);
            this.updatedAt = new Date();
        }
    }
    
    // Check if overdue
    isOverdue(): boolean {
        if (!this.dueDate || this.status === 'completed') return false;
        return new Date() > this.dueDate;
    }
    
    // Display format
    toString(): string {
        const statusEmoji = {
            'pending': '⏳',
            'in-progress': '🔄',
            'completed': '✅'
        };
        
        const priorityEmoji = {
            'low': '🟢',
            'medium': '🟡',
            'high': '🔴'
        };
        
        let str = `${statusEmoji[this.status]} ${priorityEmoji[this.priority]} ${this.title}`;
        
        if (this.isOverdue()) {
            str += ' ⚠️ OVERDUE';
        }
        
        return str;
    }
}
```

---

### Step 5: Create Task Manager (src/TaskManager.ts)

```typescript
import { Task } from './Task';
import { MemoryStorage, IStorage } from './Storage';
import { 
    Task as ITask, 
    CreateTaskInput, 
    UpdateTaskInput, 
    TaskFilters,
    TaskStatus 
} from './types';

export class TaskManager {
    private storage: IStorage<ITask>;
    
    constructor(storage?: IStorage<ITask>) {
        this.storage = storage ?? new MemoryStorage<ITask>();
    }
    
    // Create a new task
    createTask(input: CreateTaskInput): Task {
        const task = new Task(input);
        this.storage.add(task);
        return task;
    }
    
    // Get all tasks
    getAllTasks(): ITask[] {
        return this.storage.getAll();
    }
    
    // Get a single task
    getTask(id: string): ITask | undefined {
        return this.storage.getById(id);
    }
    
    // Update a task
    updateTask(id: string, updates: UpdateTaskInput): ITask | undefined {
        return this.storage.update(id, updates);
    }
    
    // Delete a task
    deleteTask(id: string): boolean {
        return this.storage.delete(id);
    }
    
    // Filter tasks
    filterTasks(filters: TaskFilters): ITask[] {
        return this.storage.filter(task => {
            if (filters.status && task.status !== filters.status) {
                return false;
            }
            if (filters.priority && task.priority !== filters.priority) {
                return false;
            }
            if (filters.tag && !task.tags.includes(filters.tag)) {
                return false;
            }
            return true;
        });
    }
    
    // Get tasks by status
    getTasksByStatus(status: TaskStatus): ITask[] {
        return this.filterTasks({ status });
    }
    
    // Get overdue tasks
    getOverdueTasks(): ITask[] {
        const now = new Date();
        return this.storage.filter(task => {
            if (!task.dueDate || task.status === 'completed') return false;
            return new Date(task.dueDate) < now;
        });
    }
    
    // Get statistics
    getStats(): {
        total: number;
        pending: number;
        inProgress: number;
        completed: number;
        overdue: number;
    } {
        const tasks = this.getAllTasks();
        const now = new Date();
        
        return {
            total: tasks.length,
            pending: tasks.filter(t => t.status === 'pending').length,
            inProgress: tasks.filter(t => t.status === 'in-progress').length,
            completed: tasks.filter(t => t.status === 'completed').length,
            overdue: tasks.filter(t => {
                if (!t.dueDate || t.status === 'completed') return false;
                return new Date(t.dueDate) < now;
            }).length
        };
    }
}
```

---

### Step 6: Main Application (src/index.ts)

```typescript
import { TaskManager } from './TaskManager';
import { Task } from './Task';

// Create task manager
const manager = new TaskManager();

console.log('📋 Task Manager Demo\n');
console.log('='.repeat(50));

// Create some tasks
const task1 = manager.createTask({
    title: 'Learn TypeScript',
    description: 'Complete the TypeScript course',
    priority: 'high',
    tags: ['learning', 'typescript']
});

const task2 = manager.createTask({
    title: 'Build a project',
    priority: 'medium',
    dueDate: new Date(Date.now() - 86400000), // Yesterday (overdue!)
    tags: ['project']
});

const task3 = manager.createTask({
    title: 'Review code',
    priority: 'low',
    tags: ['code-review']
});

console.log('\n✨ Created Tasks:');
manager.getAllTasks().forEach(task => {
    const t = task as Task;
    console.log(`  ${t.toString()}`);
});

// Update task status
console.log('\n🔄 Updating task status...');
const taskToUpdate = manager.getTask(task1.id);
if (taskToUpdate) {
    manager.updateTask(task1.id, { status: 'in-progress' });
    console.log(`  Started: ${taskToUpdate.title}`);
}

manager.updateTask(task3.id, { status: 'completed' });
console.log(`  Completed: ${task3.title}`);

// Show filtered tasks
console.log('\n📊 Pending Tasks:');
manager.getTasksByStatus('pending').forEach(task => {
    console.log(`  ⏳ ${task.title}`);
});

console.log('\n⚠️ Overdue Tasks:');
const overdue = manager.getOverdueTasks();
if (overdue.length === 0) {
    console.log('  No overdue tasks!');
} else {
    overdue.forEach(task => {
        console.log(`  🔴 ${task.title}`);
    });
}

// Show statistics
console.log('\n📈 Statistics:');
const stats = manager.getStats();
console.log(`  Total: ${stats.total}`);
console.log(`  Pending: ${stats.pending}`);
console.log(`  In Progress: ${stats.inProgress}`);
console.log(`  Completed: ${stats.completed}`);
console.log(`  Overdue: ${stats.overdue}`);

console.log('\n' + '='.repeat(50));
console.log('✅ Demo complete!');
```

---

## ▶️ Run the Project

```bash
npm run dev
```

---

## ✨ Challenges (Extend the Project!)

1. **Add file persistence** - Save/load tasks from JSON file
2. **Add CLI interface** - Interactive command-line menu
3. **Add due date reminders** - Tasks due within 24 hours
4. **Add task categories/projects** - Group related tasks
5. **Add recurring tasks** - Daily/weekly tasks
6. **Add search** - Search by title/description
7. **Add sorting** - Sort by date, priority, status
8. **Add subtasks** - Nested task structure

---

## 🏆 Success Criteria

- [ ] All TypeScript files compile without errors
- [ ] Tasks can be created with proper types
- [ ] Tasks can be updated and deleted
- [ ] Filtering works correctly
- [ ] Statistics are accurate
- [ ] Generic storage is reusable

---

Good luck! 🚀
